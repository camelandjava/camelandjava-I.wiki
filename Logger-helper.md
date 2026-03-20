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
