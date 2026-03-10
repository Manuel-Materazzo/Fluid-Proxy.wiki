# `/header`

This is the standard way to use Fluid-Proxy, this endpoint is designed to be compatible with http/https proxy standards while still providing an easy  way to manipulate both the request sent to the target website and the response received by using headers.

The /header endpoint accepts a variety of parameters, each offering a some degree of customization for your web requests and responses. From changing the request method and body to modifying the response headers and body, this endpoint provides comprehensive control over your HTTP/HTTPS interactions.

> [!NOTE]  
> This endpoint can be invoked with any method (`GET`,`DELETE`,`OPTIONS`...) and by default will use the same method to request the proxied url. To change this behaviour, you can use the `requestMethod` parameter.

In the following sections, we’ll explore each parameter in detail, providing a description and an example for each one.

***

### Params
#### Request Manipulation
| Parameter | Description | Example |
| :-- | :-- | :-- |
| `requestUrl` | The url to fetch | `http://example.com` |
| `requestHeaders` | Every key-value pair within this object will be sent to the proxed URL while fetching. |`{"referer":"http://example.com/","foo":"bar"}` | 
| `requestBody` | This object will be sent as it is to the proxed URL as the request body while fetching. |`{"foo":"bar"}`
| `requestMethod` | The method to use for the request, can be `GET`, `POST`, `PUT`, `PATCH`, `DELETE` or `OPTIONS`. Any non-standard method should also be fine. |`GET` |

#### Response Manipulation
| Parameter | Description | Example |
| :-- | :-- | :-- |
| `responseHeaders` | Every key-value pair within this object will be added/replaced to the fetched response headers. Note that common permissive CORS and X-Frame-Options headers are already added by default. | `{"referer":"http://example.com/","foo":"bar"}` |
| `responseBodyHtmlAppend` | Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **last child** of every matched element. Works only with HTML responses. |`{"body":"<p>hello from the bottom of the page</p>"}` |
| `responseBodyHtmlPrepend` |Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **first child** of every matched element. Works only with HTML responses. | `{"body":"<style>background: red;</style>"}` |
| `responseBodyRegexReplace` | Every `key` within this object represents a **RegExp expression**. After the proxed URL is fetched, the body will be searched with every RegExp, and any matches will be replaced with the `value`. Patterns are validated for safety; unsafe regex patterns that could cause catastrophic backtracking are rejected. |`{"\d+":"numbers begone!"}` |
| `responseRewriteUrls` | When enabled, will edit the fetched response body and rewrite any relative URL to a full proxied URL. |`true` |
| `responseProxyUrlsAttributeOnly` | When URL rewriting is enabled, controls whether URL replacement is limited to HTML attributes only (`href`, `src`, `action`, etc.) or applied to the entire body. Defaults to `true`. Set to `false` for legacy full-body replacement. |`false` |

#### Error Manipulation
| Parameter | Description | Example |
| :-- | :-- | :-- |
| `errorStatusAlwaysOk` | Ignores the status code returned by the fetched url and always returns 200OK along with the error message. | `true` | `true` |
| `errorResponseType` | Reformats the body of the error response. Valid options are:<ul><li>`default`: a custom error message along with the status code and the error message from the original url.</li><li>`text`: only the unchanged error message from the original url.</li><li>`json`: a custom error message, the original error message and the status code formatted in json fashion.</li><li>`httpcats`: an image of a cat portraying the status code.</li></ul>| `json` |  

## Sample Call
```
curl --location 'localhost:3000/header' \
--header 'requestUrl: https://example.com' \
--header 'responseHeaders: {"foo":"bar"}' \
--header 'responseBodyHtmlAppend: {"body":"<p>body tag append</p>"}' \
--header 'responseBodyHtmlPrepend: {"body":"<p>body tag prepend</p>"}' \
--header 'responseBodyRegexReplace: {"Example Domain":"Regex content replacement"}'
```
Will return https://example.com/ with a `foo: bar` header, the main H1 replaced with "Regex content replacement", a "body tag prepend" at the start and "body tag append" at the end of the body.
