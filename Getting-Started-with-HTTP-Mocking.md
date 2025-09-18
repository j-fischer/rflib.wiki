### Overview
RFLIB's HTTP Mocking Framework provides a powerful and flexible way to simulate HTTP responses in Salesforce, allowing developers to test integrations without actual external systems. This is especially beneficial in isolated development and training environments or when the actual endpoint is under development.

### Benefits of Using HTTP Mocking
1. **Isolated Testing**: Enables testing in environments without connectivity to external systems.
2. **Parallel Development**: Facilitates development and testing when the actual endpoint is still being developed. Mocks can use agreed-upon protocols and sample payloads, making the transition to live integration seamless once mocks are disabled.

### Enabling HTTP Mocking
To enable HTTP mocking:
1. Navigate to **RFLIB Global Settings** in Salesforce Setup.
2. Set `Http_Mocking_Enabled` to `TRUE` to activate the mocking framework.
3. Additional settings include:
   - `Http_Mocking_Allow_In_Production`: Allows mocking in production environments when needed.
   - `Http_Mocking_Throw_Error_If_Mock_Not_Found`: Configures the system to throw an error if no matching mock endpoint is found.

See the [Global Config Settings page ](https://github.com/j-fischer/rflib/wiki/Global-Config-Settings) for more details.

### Configuring Mock Endpoints
To configure a mock endpoint, create a new record in the RFLIB HTTP Mock Endpoint (`rflib_HTTP_Mock_Endpoint__mdt`) metadata type with the following fields:
- **HTTP_Method__c**: The HTTP method (GET, POST, etc.)
- **URL_Pattern__c**: Regex pattern to match the request URL.
- **Payload_Pattern__c**: Regex pattern to match the request payload.
- **Response_Status__c**: The HTTP status code to return.
- **Response_Payload__c**: The payload to return in the response.
- **Is_Active__c**: Flag to enable or disable the mock endpoint.

Here is a sample configuration: 

![Mock Endpoint Configuration Sample](https://github.com/j-fischer/rflib/blob/master/screenshots/Mock_Endpoint_Configuration_Sample.png)

## Quick Setup Guide

### Step 1: Enable HTTP Mocking
1. Navigate to **Setup → Custom Settings → RFLIB Global Settings**
2. Set `Http_Mocking_Enabled` to `TRUE`
3. Optional: Configure additional settings as needed

*[Screenshot Placeholder: Global Settings HTTP Mocking configuration]*

### Step 2: Create Mock Endpoints
Create records in the **RFLIB HTTP Mock Endpoint** Custom Metadata Type:

*[Screenshot Placeholder: Mock Endpoint configuration form]*

### Step 3: Use rflib_HttpRequest in Your Code

⚠️ **Important:** Always use `rflib_HttpRequest` instead of the standard Apex `HttpRequest` to enable mocking functionality.

**Basic Example:**
```apex
// Create an instance of rflib_HttpRequest (not standard HttpRequest!)
rflib_HttpRequest request = new rflib_HttpRequest();
request.setEndpoint('https://api.example.com/data');
request.setMethod('POST');
request.setBody('{"query": "info"}');

// Send the request - automatically mocked if enabled
HttpResponse response = request.send();

// Process response (works the same in both mocked and real scenarios)
if (response.getStatusCode() == 200) {
    String responseBody = response.getBody();
    // Process successful response
} else {
    // Handle error response
    System.debug('Request failed: ' + response.getStatusCode());
}
```

**Real-world Integration Example:**
```apex
public class ExternalApiService {
    private static final rflib_Logger LOGGER = rflib_LoggerUtil.getFactory().createLogger('ExternalApiService');
    
    public String fetchCustomerData(String customerId) {
        rflib_HttpRequest request = new rflib_HttpRequest();
        request.setEndpoint('https://api.company.com/customers/' + customerId);
        request.setMethod('GET');
        request.setHeader('Authorization', 'Bearer ' + getAuthToken());
        
        try {
            HttpResponse response = request.send();
            LOGGER.info('Customer API response: {0}', response.getStatusCode());
            
            if (response.getStatusCode() == 200) {
                return response.getBody();
            } else {
                throw new CalloutException('API call failed: ' + response.getStatusCode());
            }
        } catch (Exception e) {
            LOGGER.error('Failed to fetch customer data', e);
            throw e;
        }
    }
}
```

---

## Mock Configuration Examples

### Example 1: Simple GET Request Mock
```
HTTP Method: GET
URL Pattern: https://api\.example\.com/users/.*
Response Status: 200
Response Payload: {"users": [{"id": 1, "name": "Test User"}]}
Is Active: true
```

### Example 2: POST Request with Payload Matching
```
HTTP Method: POST
URL Pattern: https://api\.example\.com/orders
Payload Pattern: .*"product":"laptop".*
Response Status: 201
Response Payload: {"orderId": "12345", "status": "created"}
Is Active: true
```

### Example 3: Error Simulation
```
HTTP Method: GET
URL Pattern: https://api\.example\.com/error-test
Response Status: 500
Response Payload: {"error": "Internal Server Error"}
Is Active: true
```

*[Screenshot Placeholder: Multiple mock endpoint configurations]*

---

## Advanced Features

### Regex Pattern Matching
- **URL Patterns**: Use regex to match multiple endpoints
  - `https://api\.example\.com/users/.*` matches any user ID
  - `https://.*\.salesforce\.com/.*` matches any Salesforce domain
  
- **Payload Patterns**: Match request body content
  - `.*"action":"create".*` matches requests with create action
  - `.*customerId.*` matches requests containing customerId field

### Environment-Specific Configuration
**Development/Sandbox:**
```
Http_Mocking_Enabled: TRUE
Http_Mocking_Allow_In_Production: FALSE
Http_Mocking_Throw_Error_If_Mock_Not_Found: TRUE
```

**Production (Emergency Override):**
```
Http_Mocking_Enabled: FALSE
Http_Mocking_Allow_In_Production: TRUE  (only if needed)
Http_Mocking_Throw_Error_If_Mock_Not_Found: FALSE
```

---

## Troubleshooting

### Issue 1: "Mock not being used"
**Checklist:**
1. ✅ `Http_Mocking_Enabled` is `TRUE`
2. ✅ Using `rflib_HttpRequest` (not standard `HttpRequest`)
3. ✅ Mock endpoint record is **Active**
4. ✅ URL pattern matches exactly (use regex tester)
5. ✅ HTTP method matches exactly

### Issue 2: "Pattern not matching"
**Solutions:**
- Test regex patterns using online tools
- Use `.*` for flexible matching
- Remember to escape special characters (`.` becomes `\.`)
- Check case sensitivity

### Issue 3: "Production concerns"
**Best Practices:**
- Never enable mocking in production unless absolutely necessary
- Use `Http_Mocking_Allow_In_Production: FALSE` to prevent accidents
- Monitor logs for unexpected mock usage
- Document all mock configurations

*[Screenshot Placeholder: HTTP Mocking troubleshooting workflow]*

---

## Next Steps

1. **Start Simple**: Create one GET request mock
2. **Test Thoroughly**: Verify mocking works in your integration
3. **Expand Gradually**: Add more complex mocks as needed
4. **Monitor Usage**: Use logging to track mock effectiveness

**Related Topics:**
- [Global Config Settings](Global-Config-Settings) - Configure mocking settings
- [Logging](Getting-Started-with-Logging) - Monitor HTTP requests and responses
- [Feature Switches](Getting-Started-with-Feature-Switches) - Control mocking per environment
