import com.travelers.integrationgateway.common.route.LogRoute;
import com.travelers.integrationgateway.quote.retrievequote.route.RetrieveQuoteRoute;
import org.apache.camel.RoutesBuilder;
import org.apache.camel.builder.AdviceWith;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.test.junit5.CamelTestSupport;
import org.json.JSONObject;
import org.junit.jupiter.api.Test;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import static com.travelers.integrationgateway.common.util.CommonConstants.RESPONSE_FORMAT:
import static com.travelers.integrationgateway.util.Constants.*;
import static org.apache.camel.util.PropertiesHelper.asProperties;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class RetrieveQuoteRouteTest extends CamelTestSupport {

public boolean isUseAdviceWith() { return true; }

@Override

protected Properties useOverride PropertiesWithPropertiesComponent() {

return asProperties("cloudapi.base.url", "https://mock.com", "job.base.url", "/job/v1/jobs","custom.quoteretrieve.url","/trvpl/);
}

@Override
protected RoutesBuilder createRouteBuilder() throws Exception {
return new RetrieveQuoteRoute();
}

@Test
public void testRetrieveQuoteRoute_ThrowsSchemaValidation() throws Exception {

Path requestPath = Path.of(first "src/test/java/testdata/retrievequote/RETRIEVE_QUOTE_CLOUDAPI_SUCCESS_RESPONSE.json");

String cloudResponse Files.readString (requestPath);

AdviceWith.adviceWith(context.getRouteDefinition(id: "validateRetrieveQuote"), context, () {

interceptSendToEndpoint("https:")
.skipSendToOriginal Endpoint()
.setheader(name: "CamelHttpResponseCode", constant( value: 200))
.setBody(simple (cloudResponse))
.to("sock:result");

Map<String, Object> headers = new HashMap<>();

headers.put("quoteld", "123");
headers.put("x-app-correlationid", "123");
headers.put("x-app-correlationid", "123");
headers.put("x-app-env", "int3");
headers.put("x-app-usercontext","{ \"userId\": \"xyz\", \"prodId\":\"PROD-xyz\", \"virtualUser\":\"Boat-AGENT-62-VirtualUser\",\"process
headers.put(RESPONSE FORMAT, JSON");
context.addRoutes(new LogRoute());

context.start();

String actualResponse = (String) template.requestBodyAndHeaders (VALIDATE_RETRIEVE QUOTE ROUTE, body", headers, String.class);

String expectedResponse = "{\"operationStatus\":{\"statusCode\":\"Failure\",\"error\":[{\"code\":\"2001\",\"message\":\"quoteVersionId}";

assertEquals(expectedResponse, actualResponse);