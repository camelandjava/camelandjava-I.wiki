package trvpl.common.integration.rest;

// Required imports
uses gw.surepath.suite.integration.logging.StructuredLogger
uses org.apache.commons.lang3.StringUtils
uses org.apache.http.HttpResponse
uses org.apache.http.HttpStatus
uses org.apache.http.NameValuePair
uses org.apache.http.client.ServiceUnavailableRetryStrategy
uses org.apache.http.client.config.RequestConfig
uses org.apache.http.client.methods.CloseableHttpResponse
uses org.apache.http.client.methods.HttpGet
uses org.apache.http.client.methods.HttpPost
uses org.apache.http.client.utils.URLEncodedUtils
uses org.apache.http.entity.StringEntity
uses org.apache.http.impl.client.DefaultHttpRequestRetryHandler
uses org.apache.http.impl.client.HttpClientBuilder
uses org.apache.http.impl.client.HttpClients
uses org.apache.http.protocol.HttpContext
uses org.apache.http.util.EntityUtils
uses trvpl.common.integration.ApplicationConstants
uses trvpl.common.integration.util.CustomUtil
uses trvpl.tpb.TPBCommonConstants
uses java.nio.charset.StandardCharsets

/**
 * Implements REST service POST and GET calls including OAuth flow
 */
abstract class RestApiClient {
    private static final var _LOGGER = StructuredLogger.INTEGRATION_CUSTOM
    private static final var _PARAMETERSIGN = "+"
    private static final var RETRY_INTERVAL = 1000

    // Declare fields
    private var _socketTimeout: Integer
    private var _connectTimeout: Integer
    private var _requestConnectTimeout: Integer
    private var _retryCount: Integer
    private var _httpClientBuilder: HttpClientBuilder
    private var _isOAuthEnabled: boolean
    private var _targetUrl: String

    /**
     * Constructor for RestApiClient
     */
    protected construct(targetUrl : String, socketTimeout : Integer, retryCount : Integer, isOAuthEnabled : boolean) {
        _socketTimeout = socketTimeout
        _connectTimeout = socketTimeout
        _requestConnectTimeout = socketTimeout
        _retryCount = retryCount
        _isOAuthEnabled = isOAuthEnabled
        _targetUrl = targetUrl
        _httpClientBuilder = initializeHttpClientBuilder()
    }

    protected function initializeHttpClientBuilder() : HttpClientBuilder {
        var defaultRequestConfig = RequestConfig.custom()
            .setSocketTimeout(_socketTimeout)
            .setConnectTimeout(_connectTimeout)
            .setConnectionRequestTimeout(_requestConnectTimeout)
            .build()
        var httpClientBuilder = HttpClients.custom()
            .setDefaultRequestConfig(defaultRequestConfig)
            .setRetryHandler(new DefaultHttpRequestRetryHandler(_retryCount, false))
            .setServiceUnavailableRetryStrategy(customRetryStrategy(_retryCount))
        return httpClientBuilder
    }

    private function customRetryStrategy(retryCount : Integer) : ServiceUnavailableRetryStrategy {
        return new ServiceUnavailableRetryStrategy() {
            override function retryRequest(httpResponse : HttpResponse, executionCount : int, httpContext : HttpContext) : boolean {
                if (executionCount > retryCount) return false
                if (httpResponse.getStatusLine().getStatusCode() == HttpStatus.SC_BAD_GATEWAY) return true
                return false
            }
            override function getRetryInterval() : int {
                return RETRY_INTERVAL
            }
        }
    }

    protected function getAuthToken(serviceName : String) : String {
        return TokenUtil.getAuthorizationToken(serviceName)
    }

    protected function handResponse(response : CloseableHttpResponse, serviceName : String) : String {
        var statusCode = response.getStatusLine().getStatusCode()
        _LOGGER.debug("Response from ${serviceName} with status ${statusCode}")
        if (statusCode != HttpStatus.SC_OK) {
            _LOGGER.error("${serviceName} call failed with status - ${response.getStatusLine()}")
            throw new Exception("${serviceName} call failed with status - ${response.getStatusLine()}")
        }
        var ret = EntityUtils.toString(response.getEntity())
        _LOGGER.debug("RestApiClient : Response from ${serviceName}: " + ret)
        return ret
    }

    public property get GetRequestHeaders() : HashMap {
        return new HashMap() {
            ApplicationConstants.X_APP_CORRELATIONID -> CustomUtil.getTrvCorrelationId(),
            ApplicationConstants.REST_API_HEADER_CONTENT_TYPE -> getContentType(),
            ApplicationConstants.REST_API_HEADER_ACCEPT -> getContentType(),
            ApplicationConstants.REST_API_HEADER_X_APP_ENV -> getAppEnvHeader()
        }
    }

    protected function setHttpHeaders(params : AbstractHttpMessage) {
        GetRequestHeaders.entrySet().each(\elt -> params.setHeader(elt.Key as String, StringUtils.trimToEmpty(elt.Value as String)))
    }

    // Utility functions for path and query param construction
    protected function setUrlParameters(params : List<NameValuePair>) : String {
        return new StringBuilder(_targetUrl).append(_PARAMETERSIGN).append(URLEncodedUtils.format(params, StandardCharsets.UTF_8.toString())).toString()
    }
    protected function setPathParameters(params : List<String>) : String {
        return new StringBuilder(_targetUrl).append(URLEncodedUtils.format(params as Iterable<String>, StandardCharsets.UTF_8)).toString()
    }

    protected function setPathAndQueryParameters(pathparams : List<NameValuePair>, queryparams : List<NameValuePair>) : String {
        return new StringBuilder(_targetUrl)
            .append(_PARAMETERSIGN)
            .append(URLEncodedUtils.format(pathparams as Iterable<String>, StandardCharsets.UTF_8.toString()))
            .concat(new StringBuilder().append(_PARAMETERSIGN).append(URLEncodedUtils.format(queryparams, StandardCharsets.UTF_8.toString())).toString())
    }

    /**
     * Execute a GET call
     */
    function getIt(pTarget : String) : String {
        var serviceName = getServiceName()
        var ret : String
        var httpGet = new HttpGet(pTarget)
        _LOGGER.debug("GET request invoked with Target - ${pTarget} for service ${serviceName}")
        if (_isOAuthEnabled) {
            httpGet.setHeader("Authorization", "Bearer " + getAuthToken(serviceName))
        }
        setHttpHeaders(httpGet)
        using (var httpClient = _httpClientBuilder.build(), var response = httpClient.execute(httpGet)) {
            if (response != null) {
                ret = handResponse(response, serviceName)
            } else {
                _LOGGER.error("An error occured while calling ${serviceName} - null response from service")
                throw new Exception("An error occured while calling ${serviceName} - null response from service")
            }
        }
        return ret
    }

    /**
     * Execute a POST call
     */
    function postIt(request : String) : String {
        var serviceName = getServiceName()
        var resp : String
        _LOGGER.debug("POST request invoked for pTarget:${_targetUrl} calling ${serviceName} with payload->${request}")
        var httpPost = new HttpPost(_targetUrl)
        httpPost.setEntity(new StringEntity(request))
        if (_isOAuthEnabled) {
            httpPost.setHeader("Authorization", "Bearer " + getAuthToken(serviceName))
        }
        setHttpHeaders(httpPost)
        using (var httpClient = _httpClientBuilder.build(), var response = httpClient.execute(httpPost)) {
            if (response != null) {
                resp = handResponse(response, serviceName)
            } else {
                _LOGGER.error("An error occured while calling ${serviceName} - null response from service")
                throw new Exception("An error occured while calling ${serviceName} - null response from service")
            }
        }
        return resp
    }

    // Abstracts for environment, service and content
    abstract function getServiceName() : String
    abstract function getAppEnvHeader() : String
    abstract function getContentType() : String
}
