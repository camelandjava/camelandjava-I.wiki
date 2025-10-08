package com.example.camel.processors;

import org.apache.camel.Exchange;
import org.apache.camel.Processor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
public class CommonLogProcessor implements Processor {

    private static final Logger LOG = LoggerFactory.getLogger(CommonLogProcessor.class);

    @Override
    public void process(Exchange exchange) {
        // Fetch metadata from headers and properties
        String routeId = exchange.getFromRouteId();
        String jobId = exchange.getIn().getHeader("jobId", String.class);
        String sessionId = exchange.getIn().getHeader("sessionId", String.class);
        String correlationId = exchange.getIn().getHeader(Exchange.CORRELATION_ID, String.class);
        Long startTime = exchange.getProperty("startTime", Long.class);
        Long endTime = System.currentTimeMillis();
        Integer httpStatus = exchange.getMessage().getHeader(Exchange.HTTP_RESPONSE_CODE, Integer.class);

        long duration = (startTime != null) ? (endTime - startTime) : 0;

        // Log the collected details in a clear, structured message
        LOG.info("Route={}, JobID={}, SessionID={}, CorrelationID={}, StartTime={}, EndTime={}, DurationMs={}, HTTPStatus={}",
                routeId,
                safeValue(jobId),
                safeValue(sessionId),
                safeValue(correlationId),
                safeValue(startTime),
                endTime,
                duration,
                safeValue(httpStatus));
    }

    // Helper method to safely handle null values in logs
    private String safeValue(Object value) {
        return (value != null) ? value.toString() : "N/A";
    }
}

