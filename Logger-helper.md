public class LogHelper {

    private static ProducerTemplate producerTemplate;

    public static Processor logger(String status, String activity) {
        return exchange -> {
            // 1. Set the headers based on your arguments
            exchange.getIn().setHeader("log.status", status);
            exchange.getIn().setHeader("log.activity", activity);

            // 2. Initialize template if needed
            if (producerTemplate == null) {
                synchronized (LogHelper.class) {
                    if (producerTemplate == null) {
                        producerTemplate = exchange.getContext().createProducerTemplate();
                        producerTemplate.start();
                    }
                }
            }

            // 3. Fire-and-forget (Asynchronous WireTap behavior)
            producerTemplate.asyncSendBodyAndHeaders(
                CommonConstants.LOG_ROUTE,
                exchange.getIn().getBody(),
                exchange.getIn().getHeaders()
            );
        };
    }
}




private Processor tap(String eventType, String logPoint) {
    return exchange -> {
        // 1. Create a shallow copy of headers and capture body
        // This ensures the main route and log route don't conflict
        Map<String, Object> headers = new HashMap<>(exchange.getIn().getHeaders());
        Object body = exchange.getIn().getBody();

        // 2. Set your specific arguments as headers
        headers.put("eventType", eventType);
        headers.put("logPoint", logPoint);

        // 3. Thread-safe ProducerTemplate initialization
        if (producerTemplate == null) {
            synchronized (this) {
                if (producerTemplate == null) {
                    producerTemplate = exchange.getContext().createProducerTemplate();
                    producerTemplate.start();
                }
            }
        }

        // 4. Asynchronous Fire-and-Forget (The WireTap behavior)
        // We use InOnly so the main route never waits for a response
        producerTemplate.asyncSend(LOG_ROUTE, innerExchange -> {
            innerExchange.getIn().setBody(body);
            innerExchange.getIn().setHeaders(headers);
            innerExchange.setPattern(ExchangePattern.InOnly);
        });
    };
}



