package com.travelers.integrationgateway.common.model;

public class LogEvent {

    private String quoteNumber;
    private String quoteId;
    private String userId;
    private String prodId;
    private String virtualUser;
    private String processor;
    private String accountId;
    private String checksum;
    private String quoteVersionId;
    private String policyNumber;
    private String sessionGuid;
    private String correlationId;
    private String eventCorrelationId;
    private String transactionId;
    private String eventType;
    private String durationMs;
    private String service;
    private String status;
    private String xAppEnv;
    private String applicationName;
    private String message;
    private String payload;
    private String errorMessage;
    private String policyTypeCd;
    private String asOfDate;

    public String getQuoteNumber() { return quoteNumber; }
    public void setQuoteNumber(String quoteNumber) { this.quoteNumber = quoteNumber; }

    public String getQuoteId() { return quoteId; }
    public void setQuoteId(String quoteId) { this.quoteId = quoteId; }

    public String getPolicyNumber() { return policyNumber; }
    public void setPolicyNumber(String policyNumber) { this.policyNumber = policyNumber; }

    public String getCorrelationId() { return correlationId; }
    public void setCorrelationId(String correlationId) { this.correlationId = correlationId; }

    public String getEventCorrelationId() { return eventCorrelationId; }
    public void setEventCorrelationId(String eventCorrelationId) { this.eventCorrelationId = eventCorrelationId; }

    public String getTransactionId() { return transactionId; }
    public void setTransactionId(String transactionId) { this.transactionId = transactionId; }

    public String getEventType() { return eventType; }
    public void setEventType(String eventType) { this.eventType = eventType; }

    public String getChecksum() { return checksum; }
    public void setChecksum(String checksum) { this.checksum = checksum; }

    public String getQuoteVersionId() { return quoteVersionId; }
    public void setQuoteVersionId(String quoteVersionId) { this.quoteVersionId = quoteVersionId; }

    public String getErrorMessage() { return errorMessage; }
    public void setErrorMessage(String errorMessage) { this.errorMessage = errorMessage; }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append("SessionGuid=").append(sessionGuid).append("||");
        sb.append("AccountId=").append(accountId).append("||");
        sb.append("QuoteNumber=").append(quoteNumber).append("||");
        sb.append("QuoteId=").append(quoteId).append("||");
        sb.append("QuoteVersionId=").append(quoteVersionId).append("||");
        if (policyNumber != "") sb.append("PolicyNumber=").append(policyNumber).append("||");
        sb.append("CorrelationId=").append(correlationId).append("||");
        sb.append("EventCorrelationId=").append(eventCorrelationId).append("||");
        sb.append("TransactionId=").append(transactionId).append("||");
        sb.append("Checksum=").append(checksum).append("||");
        sb.append("UserId=").append(userId).append("||");
        sb.append("ProdId=").append(prodId).append("||");
        sb.append("PolicyTypeCd=").append(policyTypeCd).append("||");
        sb.append("AsOfDate=").append(asOfDate).append("||");
        sb.append("VirtualUser=").append(virtualUser).append("||");
        sb.append("Processor=").append(processor).append("||");
        sb.append("EventType=").append(eventType).append("||");
        sb.append("DurationMs=").append(durationMs).append("||");
        sb.append("ServiceName=").append(service).append("||");
        sb.append("Status=").append(status).append("||");
        sb.append("X-App-Env=").append(xAppEnv).append("||");
        sb.append("ApplicationName=").append(applicationName).append("||");
        sb.append("Message=").append(message).append("||");
        if (payload != null) sb.append("Payload=").append(payload);
        if (errorMessage != null) sb.append("ErrorMessage=").append(errorMessage);
        return sb.toString();
    }
}
