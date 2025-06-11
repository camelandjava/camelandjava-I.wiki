public class TryTokenLeader Implements TokenLoader {

@Override
public OAuthAccessToken LoadToken(String url, String clientId, String clientSecret, Set<String> set) {

TryAuthToken trvAuthToken;

HashMap<String, String> parameters = new HashMap<>();

parameters.put("grant type", "client_credentials");
parameters.put("scope", new ArrayList<String>(set).get(0));
parameters.put("client 10", clientId);
parameters.put("client_secret", clientSecret);

String form = parameters.keySet().stream().map(key-> key+ "=" + URLEncoder.encode(parameters.get(key), StandardCharsets.UTF-8))
.collect(Collectors.joining("&"));

HttpClient client  =HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder().uri(URI.create(url)).header(name: "Content-Type", value "application/x-www-form-urlencoded")
.POST(HttpRequest.BodyPublishers.ofString(form)).build();

try
{
HttpResponse<?> response = client.send(request, HttpResponse.BodyHandlers.ofString());

Objective mapper = new ObjectMapper();
mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);

var tokenResponseTokentResponse mapper.readValue(response.body().toString(), TokenResponse.class);
trvåuthToken=new TrvAuthToken(tokenResponse.getAccess_token(), Instant.now().plusSeconds((tokenResponse.getExpires_in()) - 60));

} catch (Exception e) {
throw new UnsupportedOperationException("Unable to get Auth Token!!" + e.getMessage());
}

return tryAuthToken;