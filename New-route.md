public class SearchAndCreateAccountRoute extends RouteBuilder {

@Override

public void configure() throws Exception {

super.configure();

rest("/account/v1")

.post()

consumes("application/json")

produces("application/json")

2

3

14

15

16

17

18

19

20

21

22

23

24

25

26

27

28

29

30 B

31

32

33

e

34

35

36

37

38

39

Git TODO

Problems

Terminal

to(VALIDATE_CREATE_ACCOUNT_ROUTE);

from(VALIDATE_CREATE_ACCOUNT_ROUTE)

routeId("validateCreateAccount")

process (exchange -> {

exchange, setProperty(IG_START_TIME, System.currentTimeMillis());

exchange, setProperty(SEARCH_ACCOUNT_QUERY_PROPERTY, SEARCH ACCOUNT_QUERY_PARAMS);

process(new CommonHeaders Processor())

process(new LogHeaders Processor (HTTP START, SEARCH_AND_CREATE_ACCOUNT))

wireTap(LOG_ROUTE)

to("json-validator:classpath:schemas/account/createaccount_schema.json")

و

.onException(org.apache.camel.component.jsonvalidator.JsonValidationException.class).process(new SchemaVali

.process(new LogHeaders Processor (HTTP END, SEARCH AND CREATE_ACCOUNT))

from(CREATE ACCOUNT_MAIN_ROUTE)

routeld("createAccountRain")

setHeader("ProducerCodeIdValue").simple("$(exchangeProperty.producer InfoCodeId)")

setHeader(Exchange.CONTENT_TYPE, constant (ContentType.APPLICATION_JSON))

setHeader(Exchange.HTTP_METHOD, constant("POST"))

setBody(exchange -> exchange.getProperty("originalMessage"))

process(new ParseNullValues Processor (isPreProcessorForNull: true))

to("islt:classpath:1slt/account/createAccount.jslt").transform().body()

-process(new ParseNullValues Processor (isPreProcessorForNull: false))

process(getOAuth().getAuthProcessor (getPcScopes()))

process(exchange exchange.setProperty(CLOUDAPI_START_TIME, System.currentTimeMillis()))

.process(new LogHeaders Processor (eventType: CLOUD_CREATE_ACCOUNT HTTP_START, CLOUD_CREATE_ACCOUNT))

wireTap(LOG_ROUTE)

.toD(COMPOSITE_URL)

setBody (exchange exchange.getIn().getBody(String.class))

process(new LogHeaders Processor (eventType: CLOUD CREATE ACCOUNT HTTP END, CLOUD CREATE ACCOUNT))

wireTap(LOG_ROUTE)

.to("jslt:classpath:1slt/account/createaccountresponse.islt?allowContextHapAll=true").transform().body();