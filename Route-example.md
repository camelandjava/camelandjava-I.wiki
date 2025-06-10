public class PolicyTransactionViRoute extends IgRouteBuilder {

@Override

public void configure() throws Exception {

super.configure();

rest(path"/policy/vi/quote")

-post()

produces("application/json")

.consumes("application/json")

to (Constants.VALIDATE POLICY_V1_TRANSACTION_ROUTE);

from(Constants.VALIDATE POLICY_V1_TRANSACTION ROUTE) RouteDefinition

routeld("validatePolicy TransactionV1")

-process(exchange -> exchange.setProperty("originalMessage", exchange.getIn().getBody(String.class)))

set Body (exchange -> exchange.getProperty("originalMessage"))

.process(exchange -> exchange.setProperty(IG_START TIME, System.currentTimeMillis()))

-process(new CommonHeaders Processor())

-process(new LogHeaders Processor(HTTP_START, Constants. POLICY_TRANSACTION))

wireTap(LOG_ROUTE) WireTapDefinition<RouteDefinitions

.to("json-validator:classpath: schemas/policy/policytransaction/policytransaction_schema.json") ToDynamicDefinition

.onException(org.apache.camel.component.jsonvalidator.JsonValidationException.class).process(new SchemaValidationErrorPr

.process(new Logheaders Processor (HTTP END, Constants. POLICY TRANSACTION))

.to(LOG ROUTE)

.end()

. to(json-validator:classpath:schemas/policy/policytransaction/policytransaction schema.json") ToDynamicDefinition

.onException(org.apache.camel.component.jsonvalidator.JsonValidationException.class).process(new SchemaValidationError Processor(

.process(new Logleaders Processor (HTTP_END, Constants.POLICY_TRANSACTION))

.end() ProcessorDefinition capture of ?>

.to (Constants.SEARCH_POLICY_ROUTE) capture of ?

34

35

36

.to(LOG ROUTE)

37

38

39

48

43

43

.process(exchange -> {

var responseJson JsonObject = Jsoner.deserialize((String) exchange.getProperty("originalMessage"), new JsonObject());

var change Type String = ((JsonObject) responseJson.get("data")).getString(key "changeType");

})

exchange.getIn().setHeader(name: "changeType", changeType);

choice() ChoiceDefinition

when (simple(value: "${header.changeType) == 'policyChange' && $(header.isPolicyExists) == true"))

to(Constants.POLICY_CHANGE_V1_ROUTE)

.process(new Logieaders Processor (HTTP END, Constants. POLICY TRANSACTION))

to(LOG ROUTE)

.endChoice()

when(simple(value "$(header.changeType) ronewal' && ${header.isPolicyExists) == true"))

58

51

to(Constants.POLICY_RENEWAL ROUTE)

52

-process(new LogHeaders Processor (HTTP_END, Constants.POLICY TRANSACTION))

53

.to(LOG ROUTE).endChoice()

54

when(simple(value "$(header.changeType) == 'prefillRewrite' && ${header.isPolicyExists) == true))

55

.to(Constants.POLICY REWRITE ROUTE)

-process(new LogHeaders Processor(HTTP END, Constants.POLICY TRANSACTION))

57

.to(LOG ROUTE).endChoice()

58

otherwise()

59

process (new Logheaders Processor (HTTP END, Constants, POLICY TRANSACTION))

wireTap(LOG ROUTE).endChoice().end().end():

from(Constants.POLICY CHANGE VI ROUTE) RouteDefinition

routeld("changePolicyV1")

.setBody(exchange -> exchange.getProperty("originalMessage"))

Dyler

Abhishek Rongam

Comments

Editing

Share

Create and Share

Request Signatures

Adobe PDF

Adobe A

Dictate

Sensitivity

Editor

Add-ins

Samutivity

Editor

MWE

.process(exchange exchange.setProperty(IG_START TIME, System.currentTimeMillis()))

.process(new CommonHeaders Processor())

.process(new LogHeaders Processor (HTTP_START, Constants.POLICY_V1_CHANGE))

wireTap(LOG ROUTE) WireTapDefinition RouteDefinition>

.to("json-validator:classpath:schemas/policy/change/policychange_schema.json") ToDynamicDefinition

.onException(org.apache.camel.component.jsonvalidator.JsonValidationException.class).process(new SchenaValidationError Processor()).handled(true) OExcept

.process(new Logłeaders Processor (HTTP END, Constants. POLICY_V1_CHANGE))

.to(LOG_ROUTE)

.end() ProcessorDefinition capture of 7

doTry() TryDefinition

.to("isit:classpath:1slt/policy/change/policychangerequestv1.jslt?allowContextHapAll=true").transform().body() Processor Definition-Try Definition

.process(getGwAuth().getAuthProcessor(getPcScopes())) TryDefinition

.process(exchange exchange.setProperty(CLOUDAPI START TIME, System.currentTimeMillis()))

.process(new Logiłeaders Processor(eventType: Constants.CLOUD_POLICY_V1_CHANGE HTTP START, Constants.CLOUD_POLICY_VI_CHANGE))

wireTap(LOG ROUTE) WiselapDefinition-Try Definition>

toD(Constants. POLICY BASE URL"/" "$(exchangeProperty." Constants. EXCHANGE_POLICY_ID}" Constants.CHANGE POLICY_URL SUFFIX) ToDynamicDefinition

setBody(exchange exchange.getIn().getBody(String.class))

.process(new Logleaders Processor(eventType Constants.CLOUD_POLICY_V1 CHANGE HTTP END, Constants.CLOUD POLICY_VI_CHANGE))

process (exchange exchange.setProperty(CLOUDAPI START TIME, System.currentTimeMillis())) .process(new LogHeaders Processor(eventlype: Constants.CLOUD_POLICY_V1_CHANGE HTTP START, Constants.CLOUD POLICY VI_CHANGE))

.process(getGwAuth().getAuthProcessor(getPcScopes())) TryDefinition

wireTap(LOG_ROUTE) WireTapDefinition ToyDefinition>

toD(Constants.POLICY BASE_URL"/" "$(exchangeProperty." Constants.EXCHANGE POLICY ID+")" Constants.CHANGE POLICY_URL SUFFIX) ToDynamicDictio

.setBody(exchange -> exchange.getIn().getBody(String.class))

process(new LogHeaders Processor(eventType: Constants.CLOUD_POLICY_V1_CHANGE+ HTTP END, Constants.CLOUD_POLICY_VI CHANGE))

.wireTap(LOG_ROUTE) WireTapDefinition ToDynamicDefinition>

.process(exchange -> {

var responseJson IsonObject Jsoner.deserialize((String) exchange.getIn().getBody(), new JsonObject());

var responsentject = ((JsonObject) responseJson.get("data"));

var bodysonObject = ((JsonDbject) response.get("attributes"));

var quoteld String body.getString(key "id");

var quoteVersionDby JsonObject = ((JsonObject) body.get("jobVersion_Ext"));

var quoteVersionId String quoteVersionObj.getString(key: "id_Ext");

exchange.setProperty("quoteld", quoteId);

exchange.setProperty("quoteVersionId", quoteVersionId);

}) ToDynamicDefinition

setBody(exchange -> exchange.getProperty("originalMessage"))

.to("jslt:classpath:1slt/policy/change/updatebypassdrivererequestv1.jslt?allowContextHapAll=true").transform().body() ProcessorDefinition ToDynamicDefinition

.process(getGwAuth().getAuthProcessor(getPcScopes())) ToDynamicDefinition

.setHeader (Exchange. HTTP METHOD, constant(value: "PATCH"))

.process(exchange -> exchange.setProperty(CLOUDAPI START TIME, System.currentTimeMillis()))

process(new LogHeaders Processor(eventType: Constants.CLOUD_UPDATE BYPASS_V1 CHANGE HTTP START, Constants CLOUD UPDATE BYPASS_VI_CHANGE))

wireTap(LOG ROUTE) WireTapDefinition ToDynamicDefinition

tob(Constants.JOS BASE URL/S(exchange



