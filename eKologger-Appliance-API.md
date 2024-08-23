# `/api/{{ver}}/appliance/ekologger/{{probeIndex}}workmode`

## Description

Get/Set current ekologger workmode for selected probe.

## Supported methods

* **[GET]** 
* **[PUT]**

## Response

### Status code
* **200 OK** -  **[GET]** Body contains workmode json object. **[PUT]** ekologger workmode changed. Body is empty.
* **404 Not Found** - No ekologger appliance is connected at the moment. Body is empty.
* [500 Internal Server Error](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) - Client sent malformed json structure
### Body

* `workmode`: **number** - eKologger workmode 

### Example 

