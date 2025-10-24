import java.util.*;
import java.nio.charset.StandardCharsets;
import java.util.UUID;
import java.text.MessageFormat;
import com.fasterxml.jackson.core.JsonProcessingException;

public class CombinedHeaderProcessor implements Processor {
    private static final ObjectMapper OBJECT_MAPPER = new ObjectMapper();

    @Override
    public void process(Exchange exchange) throws Exception {
        // This is the merged process logic for handling quote ID headers.
        Object quoteId = exchange.getProperty("quoteId");
        if (quoteId == null) {
            quoteId = exchange.getIn().getHeader("quoteId");
            if (quoteId == null) {
                String request = (String) exchange.getIn().getBody(String.class);
                exchange.getIn().setBody(request);
                JsonObject responseJson = Jsoner.deserialize(request, new JsonObject());
                quoteId = ((JsonObject) responseJson.get("data")).getString("quoteID");
                if (quoteId == null) {
                    quoteId = ((JsonObject) responseJson.get("data")).getString("quoteId");
                }
            }
        }
        exchange.getIn().setHeader("quoteId", quoteId);
        exchange.getIn().setHeader("x-app-quoteid", quoteId);
        exchange.getIn().setHeader("x-app-quoteversionid", exchange.getIn().getHeader("quoteVersionId"));
    }

    private void validateOptionalHeaders(Exchange exchange, Set<ValidationMessage> errors) throws JsonValidationException, JsonProcessingException {
        // Optional header validation logic
        // Placeholder for your actual validation implementation
    }

    private void validateMandatoryHeaders(Exchange exchange, Set<ValidationMessage> errors) throws JsonValidationException, JsonProcessingException {
        // Mandatory header validation logic
        // Placeholder for your actual validation implementation
    }

    private void setHeaders(Exchange exchange, UserContext userContext) throws JsonProcessingException {
        Map<String, Object> headers = exchange.getIn().getHeaders();
        String sessionId = headers.get("x-app-sessionguid") != null ? headers.get("x-app-sessionguid").toString() : UUID.randomUUID().toString();
        exchange.getIn().setHeader("x-app-sessionguid", sessionId);
        exchange.getIn().setHeader("x-gwe-session", userContext.getUserId());
        exchange.getIn().setHeader("x-app-user", userContext.getUserId());
        exchange.getIn().setHeader("x-app-prodid", userContext.getProdId());
        exchange.getIn().setHeader("x-app-usertype", userContext.getUserType());
        exchange.getIn().setHeader("x-app-processor", userContext.getProcessor());
        exchange.getIn().setHeader("x-app-virtualuser", userContext.getVirtualUser());

        GWUserContext gwUserContext = new GWUserContext();
        String user = userContext.getVirtualUser() != null ? userContext.getVirtualUser() : userContext.getUserId();
        gwUserContext.setSub(user);
        gwUserContext.setPc_username(user);

        String gwUserContextJson = OBJECT_MAPPER.writeValueAsString(gwUserContext);
        Encoder encode = Base64.getEncoder();
        String encodeString = encode.encodeToString(gwUserContextJson.getBytes(StandardCharsets.UTF_8));
        exchange.getIn().setHeader("GW-User-Context", encodeString);
    }

    private void handleRequiredError(Exchange exchange, Set<ValidationMessage> errors, String fieldName) throws JsonValidationException {
        MessageFormat format = new MessageFormat(fieldName + " is required");
        ValidationMessage msg = ((Builder) ((Builder) (new Builder()).format(format)).code("2001")).customMessage(fieldName);
        errors.add(msg);
    }
}
