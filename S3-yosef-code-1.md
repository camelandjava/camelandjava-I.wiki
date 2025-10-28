package acc.igivanspolicy;

import com.guidewire.camel.aws2.s3.AWS2S3Operations;
import acc.igivanspolicy.localstack.LocalStackSupport;
import gw.api.ig.GwUtilities;
import gw.api.ig.logging.GwLogger;
import org.apache.camel.Exchange;
import org.apache.camel.LoggingLevel;
import org.apache.camel.builder.RouteBuilder;
import jakarta.inject.Named;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.S3Object;
import org.apache.camel.Processor;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

@Named
public class GwS3PolicyFailDownloadRoute extends RouteBuilder {

    public void configure() {
        if ("true".equals(System.getenv("LOCALSTACK_ENABLED"))) {
            connectLocalStack();
        }

        GwUtilities utilities = GwUtilities.getGwContext(getContext());
        GwLogger gwLogger = utilities.getLogUtils();
        gwLogger.info("GwS3PolicyFailDownloadRoute is calling. - 'INFO_EVENT'");
        from("direct:gwS3PolicyFailDownloadRoute")
            .routeId(this.getClass().getSimpleName() + "-2")
            .to("gws3://{{ivanspolicydownload.gws3}}")
            .setProperty("AWS2S3Operation", AWS2S3Operations.listObjects)
            .choice()
            .when(body().isNotNull())
                .log(LoggingLevel.INFO, "FileNames: The retrieved files from {{ivanspolicydownload.gws3}} are ${body}")
                .process(new Processor() {
                    @Override
                    public void process(Exchange exchange) throws Exception {
                        List<S3Object> s3Objects = exchange.getIn().getBody(List.class);
                        List<S3Object> sortedS3Objects = s3Objects.stream()
                            .sorted((o1, o2) -> o1.lastModified().compareTo(o2.lastModified()))
                            .collect(Collectors.toList());
                        exchange.getIn().setBody(sortedS3Objects);
                    }
                })
                .split().simple("${body}")
                .to("direct:processFile")
            .endChoice()
            .otherwise()
                .log(LoggingLevel.INFO, "FileNames: No files found in {{ivanspolicydownload.gws3}}!")
            .end();

        from("direct:processFile")
            .routeId("processFile")
            .onException(Exception.class)
                .log(LoggingLevel.ERROR, "Exception occurred during file processing: ${exception.message}")
                .log(LoggingLevel.ERROR, "Stack trace: ${exception.stacktrace}")
            .end()
            .process(this::setFileName)
            .log(LoggingLevel.INFO, "Processing file ${exchangeProperty.fileNameWithPrefixProp}")
            .choice()
            .when(exchangeProperty("fileNameProp").endsWith(".json"))
                .log(LoggingLevel.INFO, "processFile: Polling file ${exchangeProperty.fileNameWithPrefixProp}")
                .pollEnrich()
                .simple("gws3://${exchangeProperty.fileNameWithPrefixProp}" +
                        "?region=us-east-1" +
                        "&useDefaultCredentialsProvider=true" +
                        "&deleteAfterRead=false")
                .choice()
                .when(body().isNotNull())
                    .log(LoggingLevel.INFO, "processFile: Sending file ${exchangeProperty.fileNameProp} to iVans")
                    .to("direct:validatePayload")
                .endChoice()
                .otherwise()
                    .log(LoggingLevel.INFO, "processFile: Skipping file due to empty body")
                .endChoice()
            .otherwise()
                .log(LoggingLevel.INFO, "processFile: Skipping file due to wrong file type")
            .end();

        from("direct:validatePayload")
            .routeId("validatePayload")
            .log(LoggingLevel.INFO, "validatePayload: Starting validate for ${exchangeProperty.fileNameProp}")
            .process(exchange -> {
                RouteUtils.parsePayload(exchange, gwLogger);
            })
            .onException(Exception.class)
                .log(LoggingLevel.ERROR, "Exception occurred during validate payload: ${exception.message}")
                .log(LoggingLevel.ERROR, "Stack trace: ${exception.stacktrace}")
                .to("direct:deleteFileFromS3")
                .handled(true)
            .end()
            .to("direct:resendToIvansTokenAPI");

        // get token
        from("direct:resendToIvansTokenAPI")
            .routeId("resendToIvansTokenAPI")
            .onException(Exception.class)
                .log(LoggingLevel.ERROR, "Exception occurred during file transfer: ${exception.message}")
                .log(LoggingLevel.ERROR, "Stack trace: ${exception.stacktrace}")
            .end()
            .setHeader("carrierId", "{{ivanspolicydownload.token.carrierId}}")
            .setHeader("Content-Type", constant("application/json"))
            .setBody("{\"password\":\"{{ivanspolicydownload.token.password}}\"}")
            .toD("{{ivanspolicydownload.token.url}}?bridgeEndpoint=true&httpClient.connectTimeout={{connectiontimeout}}&socketTimeout={{readtimeout}}")
            .log("Token API Headers: ${headers}")
            .process(exchange -> {
                RouteUtils.setAuthorizationHeader(exchange);
            })
            .to("direct:resendToIvansPolicyDownloadAPI");

        // send to translation API
        from("direct:resendToIvansPolicyDownloadAPI")
            .routeId("resendToIvansPolicyDownloadAPI")
            .setHeader("Content-Type", constant("application/json"))
            .process(exchange -> {
                String agentId = exchange.getProperty("producerCode", String.class);
                gwLogger.info("agentId: " + agentId, "INFO_EVENT");
                RouteUtils.processExchangeForTranslationAPI(exchange, agentId, gwLogger);
            })
            .toD("{{ivanspolicydownload.translation.url}}?bridgeEndpoint=true&httpClient.connectTimeout={{connectiontimeout}}&socketTimeout={{readtimeout}}")
            .log("Translation API Response Headers: ${headers}")
            .log("Translation API Response Body: ${body}")
            .process(exchange -> {
                String response = exchange.getIn().getBody(String.class);
                gwLogger.info("Response from Translation API: " + response, "INFO_EVENT");
                List<String> headerKeys = new ArrayList<>(exchange.getIn().getHeaders().keySet());
                for (String header : headerKeys) {
                    exchange.getIn().removeHeader(header);
                }
                gwLogger.info("Before calling gws3DeleteFile headers: " + exchange.getIn().getHeaders(), "INFO_EVENT");
            })
            .to("direct:deleteFileFromS3");

        from("direct:deleteFileFromS3")
            .routeId("deleteFileFromS3")
            .onException(Exception.class)
                .log(LoggingLevel.ERROR, "Exception occurred during file deletion: ${exception.message}")
                .log(LoggingLevel.ERROR, "Stack trace: ${exception.stacktrace}")
            .end()
            .process(exchange -> {
                String filePath = exchange.getProperty(Constants.FILE_NAME_PREFIX_PROP, String.class);
                String deleteFileFromS3URI = "gws3://" + filePath + "?operation=" + AWS2S3Operations.deleteObject;
                gwLogger.info("deleteFileFromS3URI: " + deleteFileFromS3URI, Constants.INFO);
                exchange.setProperty("deleteFileFromS3URI", deleteFileFromS3URI, Constants.INFO);
                List<String> headerKeys = new ArrayList<>(exchange.getIn().getHeaders().keySet());
                for (String header : headerKeys) {
                    exchange.getIn().removeHeader(header);
                }
                gwLogger.info("Before calling gws3DeleteFile headers: " + exchange.getIn().getHeaders(), "INFO_EVENT");
            })
            .toD("${exchangeProperty.deleteFileFromS3URI}")
            .log(LoggingLevel.INFO, "deleteFileFromS3: Deleted ${exchangeProperty.fileNameWithPrefixProp} successfully");
    }

    private void connectLocalStack() {
        S3Client localS3Client = LocalStackSupport.createLocalS3Client();
        LocalStackSupport.createLocalBucket(localS3Client, "gw-local-s3-bucket");
        bindToRegistry("s3Client", localS3Client);
    }

    private void setFileName(Exchange exchange) {
        GwUtilities gwUtilities = GwUtilities.getGwContext(getContext());
        GwLogger gwLogger = gwUtilities.getLogUtils();
        String fileNameWithPrefix = "";
        gwLogger.info("setFileName: body is " + exchange.getIn().getBody(), Constants.INFO);
        var deployment = GwUtilities.getGwUtils(getContext()).getDeploymentId();
        var planet = deployment.get().getPlanet();
        String fileNameWithPlanetAndPrefix = exchange.getIn().getBody(S3Object.class).key();
        if ("true".equals(System.getenv("LOCALSTACK_ENABLED"))) {
            fileNameWithPrefix = exchange.getIn().getBody(S3Object.class).key();
        } else {
            fileNameWithPrefix = fileNameWithPlanetAndPrefix.substring(planet.length() + 1);
        }
        String fileName = fileNameWithPrefix.split("/")[fileNameWithPrefix.split("/").length - 1];
        gwLogger.info("setFileName: File path is " + fileNameWithPrefix, Constants.INFO);
        exchange.setProperty(Constants.FILE_NAME_PROP, fileName);
        exchange.setProperty(Constants.FILE_NAME_PREFIX_PROP, fileNameWithPrefix);
    }
}
