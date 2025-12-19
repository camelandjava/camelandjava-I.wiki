@Named
public class IvansPolicyDownloadRoute extends GwRouteBuilder {

    private static final String NOT_FOUND = "Not Found";

    @Override
    public FailureConfiguration<?> createFailureConfiguration() {
        return new AppEventsFailureConfiguration()
            .onNonRetryableExceptions(exchange -> {
                GwUtilities utilities = GwUtilities.get(getContext());
                GwLogger gwLogger = utilities.getLogUtils();
                HttpOperationFailedException exception =
                        exchange.getProperty(Exchange.EXCEPTION_CAUGHT,
                                             HttpOperationFailedException.class);
                Integer httpResponseCode = exception.getStatusCode();
                String response = exception.getResponseBody();

                if (httpResponseCode != null && httpResponseCode == 404
                        && (response == null || response.isBlank()
                            || response.contains(NOT_FOUND))) {

                    gwLogger.error("API Error: 404 occurred: " + response
                                   + " - " + exchange.getExchangeId()
                                   + " - Send to S3 for retry.", "ERROR_EVENT", exception);

                    String body = exchange.getIn().getBody().toString();
                    String timestamp = getCurrentTimestamp();
                    RouteUtils.parsePayload(exchange, gwLogger);
                    String policyNumber = exchange.getProperty("policyNumber").toString();
                    String producerCode = exchange.getProperty("producerCode").toString();
                    String filePath = getContext().getPropertiesComponent()
                            .resolveProperty("ivanspolicydownload.gws3")
                            .orElse("/pc/outbound-files/failed/ivansdownload/")
                            + policyNumber + "_" + producerCode + "_" + timestamp + ".json";

                    gwLogger.info("Sending message " + exchange.getExchangeId()
                                  + " to GWS3: " + filePath, "INFO_EVENT");

                    try (var producerTemplate = getCamelContext().createProducerTemplate()) {
                        producerTemplate.setDefaultEndpointUri("gws3://" + filePath
                                + "?expireInDays=" + 365);
                        producerTemplate.sendBodyAndHeader(body, "PolicyDownload",
                                                           exchange.getExchangeId());
                    }

                } else {
                    gwLogger.error("API Error " + httpResponseCode + " occurred: "
                                   + response + " - Do not retry.", "ERROR_EVENT", exception);
                }

                EVENT_COMMIT.process(exchange);
            }, HttpOperationFailedException.class,
               java.net.UnknownHostException.class,
               java.net.ConnectTimeoutException.class,
               java.net.SocketTimeoutException.class);
    }

    @Override
    public void configure() {
        // existing route configuration
    }
}
