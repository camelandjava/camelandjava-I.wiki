Below is the merged Java class extracted from your images, ordered and stitched according to the line numbers and visible structure in the screenshots provided. The class is named `LogRoute` and extends `IgRouteBuilder`. All visible imports, fields, methods, and logic are included. Small typos may occur due to partial visibility of some lines, so please check method signatures and field types for accuracy.


```java
package com.travelers.integrationgateway.common.route;

import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.travelers.integrationgateway.common.model.LogEvent;
import org.apache.camel.Exchange;
import org.apache.camel.util.json.JsonObject;
import org.apache.camel.util.json.Jsoner;
import org.apache.hc.core5.http.HttpStatus;
import jakarta.inject.Named;
import java.util.Optional;
import static com.travelers.integrationgateway.common.util.CommonConstants.*;

@Named
public class LogRoute extends IgRouteBuilder {
    private String applicationName;

    @Override
    public void configure() throws Exception {
        super.configure();
        Optional<String> prop = getContext().getPropertiesComponent().resolveProperty("application.name");
        if (prop.isPresent()) {
            applicationName = prop.get();
        }

        from(LOG_ROUTE)
            .routeId("logRoute")
            .process(exchange -> {
                getGwLogger().info(getLogDetails(exchange, true).toString(), "INFO_EVENT");
                getGwLogger().debug(getLogDetails(exchange, false).toString(), "DEBUG_EVENT");
            });

        from(LOG_ERROR_ROUTE)
            .routeId("LogErrorRoute")
            .process(exchange -> {
                Exception ex = exchange.getProperty("CamelExceptionCaught", Exception.class);
                if (ex != null) {
                    getGwLogger().error(getLogDetails(exchange, false).toString(), "ERROR_EVENT", ex);
                }
            });
    }

    private LogEvent getLogDetails(Exchange exchange, Boolean isInfoEvent) {
        LogEvent logEvent = new LogEvent();
        try {
            var headers = exchange.getIn().getHeaders();
            var eventType = headers.get(EVENT_TYPE) != null ? headers.get(EVENT_TYPE).toString() : "";
            var service = headers.get(SERVICE) != null ? headers.get(SERVICE).toString() : "";
            var status = getStatus(exchange, eventType);
            var infoMessage = headers.get(INFO_MESSAGE) != null ? String.format("%s", headers.get(INFO_MESSAGE).toString()) : "";

            logEvent.setAccountId(exchange.getProperty(ACCOUNT_ID) != null ? exchange.getProperty(ACCOUNT_ID).toString() : "");
            logEvent.setQuoteNumber(headers.get(QUOTE_NUMBER) != null ? headers.get(QUOTE_NUMBER).toString() : "");
            logEvent.setQuoteId(headers.get(QUOTE_ID) != null ? headers.get(QUOTE_ID).toString() : "");
            logEvent.setQuoteVersionId(headers.get(QUOTE_VERSION_ID) != null ? headers.get(QUOTE_VERSION_ID).toString() : "");
            logEvent.setPolicyNumber(headers.get(POLICY_NUMBER) != null ? headers.get(POLICY_NUMBER).toString() : "");
            logEvent.setCorrelationId(headers.get(X_APP_CORRELATIONID) != null ? headers.get(X_APP_CORRELATIONID).toString() : (headers.get(TRACEABILITY_ID) != null ? headers.get(TRACEABILITY_ID).toString() : ""));
            logEvent.setSessionGuid(headers.get(X_SESSION_GUID) != null ? headers.get(X_SESSION_GUID).toString() : "");
            logEvent.setTransactionId(headers.get(TRANSACTION_ID) != null ? headers.get(TRANSACTION_ID).toString() : "");
            logEvent.setChecksum(headers.get(X_APP_CHECKSUM) != null ? headers.get(X_APP_CHECKSUM).toString() : "");
            logEvent.setEventCorrelationId(headers.get(TRACEABILITY_ID) != null ? headers.get(TRACEABILITY_ID).toString() : "");
            logEvent.setEventType(eventType);
            logEvent.setPolicyTypeCd(headers.get(POLICY_TYPE_CODE) != null ? headers.get(POLICY_TYPE_CODE).toString() : "");
            logEvent.setAsOfDate(headers.get(AS_OF_DATE) != null ? headers.get(AS_OF_DATE).toString() : "");
            logEvent.setService(service);
            logEvent.setStatus(status);
            logEvent.setXAppEnv(headers.get(X_APP_ENV) != null ? headers.get(X_APP_ENV).toString() : "");
            logEvent.setLastUpdatedUser(headers.get(X_LASTUPDATEDUSER) != null ? headers.get(X_LASTUPDATEDUSER).toString() : "");
            logEvent.setProdId(headers.get(X_APP_PROD_ID) != null ? headers.get(X_APP_PROD_ID).toString() : "");
            logEvent.setVirtualUser(headers.get(X_VIRTUAL_USER) != null ? headers.get(X_VIRTUAL_USER).toString() : "");
            logEvent.setProcessor(headers.get(X_PROCESSOR) != null ? headers.get(X_PROCESSOR).toString() : "");
            logEvent.setApplicationName(applicationName);

            logEvent.setMessage(getMessage(service, status, infoMessage));
            logEvent.setDuration(getDurationTime(exchange, eventType));
            logEvent.setAuthToken(headers.get(AUTH_TOKEN) != null ? headers.get(AUTH_TOKEN).toString() : "");
            if (isInfoEvent && !eventType.contains(AUTH_TOKEN)) {
                logEvent.setPayload(exchange.getIn().getBody(String.class));
            }
            if (isInfoEvent) {
                if (applicationName.equals("igpolicyeventlistener")) {
                    logEvent = getPostIssuanceErrorMessage(exchange, eventType, logEvent);
                } else {
                    logEvent.setErrorMessage(getErrorMessage(exchange, eventType));
                }
            }
        } catch (Exception ex) {
            getGwLogger().warn("LogRoute : getLogDetails() : Exception - " + ex.getMessage());
        }
        return logEvent;
    }

    private String getStatus(Exchange exchange, String eventType) {
        String status = "";
        if (exchange.getProperty(LOG_STATUS_OVERRIDE) != null) {
            status = exchange.getProperty(LOG_STATUS_OVERRIDE).toString();
        } else if (eventType.endsWith(HTTP_START)) {
            status = PENDING;
        } else if (eventType.equals(TRANSFORM + HTTP_END) || eventType.equals(AUTH_TOKEN + HTTP_END)) {
            status = SUCCESS;
        } else if (exchange.getProperty("CamelExceptionCaught") != null) {
            status = FAILURE;
        } else if (eventType.equals(HTTP_END)) {
            var responseJson = Jsoner.deserialize(exchange.getIn().getBody(String.class), new JsonObject());
            if (responseJson.containsKey("operationStatus")) {
                try {
                    status = ((JsonObject) responseJson).getString("operationStatus");
                } catch (Exception e) {
                    status = responseJson.getBigDecimal("errorCode").toString().equals("0") ? SUCCESS : FAILURE;
                }
            }
        } else {
            var responseStatus = exchange.getIn().getHeader("CamelHttpResponseCode");
            if (responseStatus != null)
                status = (responseStatus.equals(HttpStatus.SC_OK) || responseStatus.equals(HttpStatus.SC_CREATED) || responseStatus.equals(HttpStatus.SC_NO_CONTENT)) ? SUCCESS : FAILURE;
        }
        return status;
    }

    private String getMessage(String service, String status, String infoMessage) {
        String prefix = status == PENDING ? "Request to : " : "Response from : ";
        return prefix + service + " - " + status + infoMessage;
    }

    private String getErrorMessage(Exchange exchange, String eventType) {
        String errorMessage = "";
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);

        var responseStatus = exchange.getIn().getHeader("CamelHttpResponseCode");
        if (responseStatus != null && eventType.startsWith("HttpEnd")) {
            if (responseStatus.equals(HttpStatus.SC_OK) || responseStatus.equals(HttpStatus.SC_CREATED) || responseStatus.equals(HttpStatus.SC_NO_CONTENT)) {
                try {
                    String cloudApiJsonResponse = exchange.getIn().getBody(String.class);
                    JsonNode root = mapper.readTree(cloudApiJsonResponse);
                    JsonNode errorDetails = root.findValue("requestError");
                    JsonNode userMessageNode = root.findValue("userMessage");
                    errorMessage = userMessageNode != null ? userMessageNode.asText() : "";
                } catch (Exception ex) {
                    errorMessage = ex.getMessage();
                }
            }
        }
        return errorMessage;
    }

    private String getDurationTime(Exchange exchange, String eventType) {
        long durationTime = 0;
        if (eventType.endsWith(HTTP_END)) {
            Object startTime = "";
            var service = eventType.replace(HTTP_END, "");
            if (eventType.equals(HTTP_END)) {
                startTime = exchange.getProperty(IG_START_TIME);
            } else if (exchange.getProperty(CLOUDAPI_START_TIME) != null) {
                startTime = exchange.getProperty(CLOUDAPI_START_TIME);
            } else {
                startTime = exchange.getProperty(service + START_TIME);
            }
            durationTime = System.currentTimeMillis() - Long.parseLong(startTime.toString());
        }
        return String.valueOf(durationTime);
    }
}
```

This reconstruction merges all parts and method logic from the images into one coherent class. Double-check all required classes/imports (`LogEvent`, `IgRouteBuilder`, constants) are available in your codebase and adjust paths/types accordingly for smooth compilation.

Sources
[1] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/1d178080-f4e8-4996-83e1-73a91c9ed649/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=tNpync68ccvrbl%2FXtfEPPr3qMOQ%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
[2] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/52ac81a3-91d4-4436-ad88-4eef4ed460e6/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=ff%2B4X4kkqIHgQO%2FuaDoB9QN0rI8%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
[3] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/ea5cefd9-ac42-4f40-be97-3e90339bf310/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=oNlXsDWpS9dN3%2B1%2F7RWun8kaIp8%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
[4] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/976252a3-f828-4007-8922-c79a023ee6d9/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=b9Vf5jvF9k817Vlt340Lkpe%2F5eg%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
[5] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/9f473a00-aa29-4627-978c-186873bf9fc4/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=UnUureArF65bdetEC1fSuu%2ByxeA%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
[6] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/c76009b3-c5c7-4891-8877-36209a8d87fc/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEZ4SD5SVQ&Signature=03vzR0XN1XjWfE0X7Qp%2FmrSzpCM%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAZ3fNXGrbiqowRG1811%2BI8J7432oVsHViE66I%2F3ZFpBAiAENpYM14YV2W4IiyiWyyYd3aQqP%2Bscb1E7fWoVAgZyDSrzBAhXEAEaDDY5OTc1MzMwOTcwNSIMIggcC49RuaMJYsv8KtAEGp8WY5xdZjQOO3EtQU4QSyAA1z8CnHY0MVAcCW15%2B0Ho40ujoPQ6aJ0TEzTXt8Vw6w4D8MLbpOXVU79rZwp%2By1KfoEbAWYXJl%2FAFa14iJGEVXO1QMnmoOeo6R7554kjm29RJtNNFJ4w0qqRawOq%2BX%2F8EP6MstxpYsSiG1PM6wDn7CPGgKKlhNS26jP8HurGmWSIS2QSFw%2FlQxV1UdWpd%2FjApTguicItOT3Uz7AEQTShMnK%2FC%2BT7LGNXLkh3AVcHXxmQnT8OxoZFDmeO7vvVBfWcpILnCJHlZs5ygHLKtu0T2jCRlwZT7c7AwilAYfHwvUzJVdSDry6FjQ6ro2A4ylcrfc3IWX3BuutjRrWJDTKlA6WuV89iGIatJGUbsyag1Y0jbsMWxuyOlZPvsI%2FowL05Qe%2Fgy2mEUh5PbQbebe3%2BB4vi4SqY4ytrZESouQZJmnmlRJn2OzZQAV0QLVngL7P8CeBO9lT6oyKtkHMvPl8W2N1TR%2BJhtrH9LaA%2FKGo8j7bKFfa5fUeO3V79iiGZAV%2BfhOmLMwGeseFpry4umBcyUd%2Fw18UqA%2FufpqL8jrd5MS%2FfQYVjyvFxaDyPhJESpLVJEtRC9xdho9H5iCIzkYjfGK%2FcbYHXQFPtn9NsSxtdnwdRnwMH4hxMmhszt6XhSKMCde7SFNzxxlwVnxFJVHrZNdYfNideFyAf66kSv9f5ckhzAkYJ0xZdvOnw430H6VjE88hgQ84pl6E8KGoqPvC4ndmD5ZqefOLTxzB8FHHuLcPVtUlQK%2FHsOb5V0zyYUUjD3p%2BzHBjqZAWdaCyKM9iBAkRGFK%2Bdng%2BIAhuNBoWBkhj%2FZLTo%2F56%2FplEQhPMTp0ltOJDynfO6kt9hJtCv7xX2f24utSgQMz1WL9WVRaoN8PoPdU4g3L6%2Fhijn7ZY583rmmd3eZYnsdTeH265FTHeK831LVZdweg%2F5o7xRJ4tNFLnmlezTEH4fawuWk6wPxXpzByjshvg4NPohiy7qUH1fsjw%3D%3D&Expires=1761285812
