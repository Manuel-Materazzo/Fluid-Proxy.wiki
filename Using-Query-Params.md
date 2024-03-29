# `GET /queryparam`
TBD
> [!IMPORTANT]  
> Query params **MUST** be UrlEncoded to avoid disasters, see examples.
***

### Params

| Parameter | Description | Example | UrlEncoded Example |
| :-- | :-- | :-- | :-- |
| `url` | The url to fetch | `http://example.com` | `http%3A%2F%2Fexample.com` |
| `requestHeaders` | Every key-value pair within this object will be sent to the proxed URL while fetching. |`{"referer":"http://example.com/","foo":"bar"}` | `%7B%22referer%22%3A%22http%3A%2F%2Fexample.com%22%2C%22foo%22%3A%22bar%22%7D` | 
| `requestBody` | This object will be sent as it is to the proxed URL as the request body while fetching. |`{"foo":"bar"}` | `%7B%22foo%22%3A%22bar%22%7D` | 
| `requestMethod` | The method to use for the request, can be `GET`, `POST`, `PUT`, `PATCH`, `DELETE` or `OPTIONS`. Any non-standard method should also be fine. |`GET` | `GET` | 
| `responseHeaders` | Every key-value pair within this object will be added/replaced to the fetched response headers. Note that common permissive CORS and X-Frame-Options headers are already added by default. | `{"referer":"http://example.com/","foo":"bar"}` | `%7B%22referer%22%3A%22http%3A%2F%2Fexample.com%22%2C%22foo%22%3A%22bar%22%7D` |
| `responseBodyHtmlAppend` | Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **last child** of every matched element. Works only with HTML responses. |`{"body":"<p>hello from the bottom of the page</p>"}` | `%7B%22body%22%3A%22%3Cp%3Ehello%20from%20the%20bottom%20of%20the%20page%3C%2Fp%3E%22%7D` | 
| `responseBodyHtmlPrepend` |Every `key` within this object represents a **CSS selector**. After the proxed URL is fetched, the body will be queried with a `querySelectorAll(key)` and the `value` will be appended as **first child** of every matched element. Works only with HTML responses. | `{"body":"<style>background: red;</style>"}` | `%7B%22body%22%3A%22%3Cstyle%3Ebackground%3A%20red%3B%3C%2Fstyle%3E%22%7D` | 
| `responseBodyRegexReplace` | Every `key` within this object represents a **RegExp expression**. After the proxed URL is fetched, the body will be searched with every RegExp, and any matches will be replaced with the `value`. |`{"\d+":"numbers begone!"}` | `%7B%22%5Cd%2B%22%3A%22numbers%20begone%21%22%7D` | 
| `responseRewriteUrls` | When enabled, will edit the fetched response body and rewrite any relative URL to a full proxied URL. For example `<link href="/css/style.css">` would be modified to `<link href="http://proxy:3000/http://example.com/css/style.css">`.|`true` | `true` | 

## Sample Call
TBD
