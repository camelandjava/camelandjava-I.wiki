public TrvFailureConfiguration(int numberOfRetries, long retryInterval) {

this.numberOfRetrios numberOfRetries;

this.retryInterval retryInterval;

Overridden methed to implement custon redelivery and retry-delay mechanisa.

Breturn RedeliveryPolicyDefinition

@Override

public RedeliveryPolicyDefinition redeliveryPolicyDefinition(){

return (new RedeliveryPolicyDefinition()).maximumRedeliveries(numberOfRetries).redeliveryDelay(ratryInterval).maximumRedeliveryDelay(1800000L)

useExponentialBackOff().backOffMultiplier(2.0),LogHandled(false),

Overridden method, that needs to be implemented to catch certain qualifying exception under Patryable Exception Category and Invoke the radelivery

Breture List OnExceptionDefinitions

@Override

public List<@nExceptionDefinition createRetryableExceptionDefinitions() {

Struction An-7

38

return this.completeRetryableExceptionDefinitions (List.of((new OnExceptionDefinition()).onException(HttpOperationFailedException.class),

Knee OnExceptionDefinition()).onException (UnsupportedüperationException.class)));