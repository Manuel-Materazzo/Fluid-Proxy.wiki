# `GET /queryparam`

This is the recomended way to use Fluid-Proxy, this endpoint is designed to easily manipulate both the request sent to the target website and the response received by using query parameters.

The GET /queryparam endpoint accepts a variety of parameters, each offering a some degree of customization for your web requests and responses. From changing the request method and body to modifying the response headers and body, this endpoint provides comprehensive control over your HTTP/HTTPS interactions.

In the following sections, we’ll explore each parameter in detail, providing a description, example usage, and URL-encoded example for each one.

> [!NOTE]  
> This endpoint can be invoked with any method (`GET`,`DELETE`,`OPTIONS`...) and by default will use the same method to request the proxied url. To change this behaviour, you can use the `requestMethod` parameter.

> [!IMPORTANT]  
> Query params **MUST** be UrlEncoded to avoid disasters, see examples.
***

### Params
#### Request Manipulation
| Parameter | Description | Example | UrlEncoded Example |
| :-- | :-- | :-- | :-- |
| `url` | The url to fetch | `http://example.com` | `http%3A%2F%2Fexample.com` |
| `requestHeaders` | Every key-value pair within this object will be sent to the proxed URL while fetching. |`{"referer":"http://example.com/","foo":"bar"}` | `%7B%22referer%22%3A%22http%3A%2F%2Fexample.com%22%2C%22foo%22%3A%22bar%22%7D` | 
| `requestBody` | This object will be sent as it is to the proxed URL as the request body while fetching. |`{"foo":"bar"}` | `%7B%22foo%22%3A%22bar%22%7D` | 
| `requestMethod` | The method to use for the request, can be `GET`, `POST`, `PUT`, `PATCH`, `DELETE` or `OPTIONS`. Any non-standard method should also be fine. |`GET` | `GET` | 

#### Response Manipulation
| Parameter | Description | Example | UrlEncoded Example |
| :-- | :-- | :-- | :-- |
| `responseHeaders` | Every key-value pair within this object will be added/replaced to the fetched response headers. Note that common permissive CORS and X-Frame-Options headers are already added by default. | `{"referer":"http://example.com/","foo":"bar"}` | `%7B%22referer%22%3A%22http%3A%2F%2Fexample.com%22%2C%22foo%22%3A%22bar%22%7D` |
| `responseBodyHtmlAppend` | Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **last child** of every matched element. Works only with HTML responses. |`{"body":"<p>hello from the bottom of the page</p>"}` | `%7B%22body%22%3A%22%3Cp%3Ehello%20from%20the%20bottom%20of%20the%20page%3C%2Fp%3E%22%7D` | 
| `responseBodyHtmlPrepend` |Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **first child** of every matched element. Works only with HTML responses. | `{"body":"<style>background: red;</style>"}` | `%7B%22body%22%3A%22%3Cstyle%3Ebackground%3A%20red%3B%3C%2Fstyle%3E%22%7D` | 
| `responseBodyRegexReplace` | Every `key` within this object represents a **RegExp expression**. After the proxed URL is fetched, the body will be searched with every RegExp, and any matches will be replaced with the `value`. Patterns are validated for safety; unsafe regex patterns that could cause catastrophic backtracking are rejected. |`{"\d+":"numbers begone!"}` | `%7B%22%5Cd%2B%22%3A%22numbers%20begone%21%22%7D` | 
| `responseRewriteUrls` | When enabled, will edit the fetched response body and rewrite any relative URL to a full proxied URL. For example `<link href="/css/style.css">` would be modified to `<link href="http://proxy:3000/http://example.com/css/style.css">`.|`true` | `true` | 
| `responseProxyUrlsAttributeOnly` | When URL rewriting is enabled, controls whether URL replacement is limited to HTML attributes only (`href`, `src`, `action`, etc.) or applied to the entire body. Defaults to `true`. Set to `false` for legacy full-body replacement. |`false` | `false` | 

#### Error Manipulation
| Parameter | Description | Example | UrlEncoded Example |
| :-- | :-- | :-- | :-- |
| `errorStatusAlwaysOk` | Ignores the status code returned by the fetched url and always returns 200OK along with the error message. | `true` | `true` |
| `errorResponseType` | Reformats the body of the error response. Valid options are:<ul><li>`default`: a custom error message along with the status code and the error message from the original url.</li><li>`text`: only the unchanged error message from the original url.</li><li>`json`: a custom error message, the original error message and the status code formatted in json fashion.</li><li>`httpcats`: an image of a cat portraying the status code.</li></ul>| `json` | `json` | 

## Sample Call
```
curl --location --globoff 'localhost:3000/queryparam/'\
'?url=https%3A%2F%2Fexample.com'\
'&responseRewriteUrls=true'\
'&responseHeaders=%7B%22foo%22%3A%22bar%22%7D'\
'&responseBodyHtmlAppend=%7B%22body%22%3A%22%3Cp%3Ebody%20tag%20append%3C%2Fp%3E%22%7D'\
'&responseBodyHtmlPrepend=%7B%22body%22%3A%22%3Cp%3Ebody%20tag%20prepend%3C%2Fp%3E%22%7D'\
'&responseBodyRegexReplace=%7B%22Example%20Domain%22%3A%22Regex%20content%20replacement%22%7D'
```
Will return https://example.com/ with the "More information..." url pointing to fluid-proxy, a `foo: bar` header, the main H1 replaced with "Regex content replacement", a "body tag prepend" at the start and "body tag append" at the end of the body.
