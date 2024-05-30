## `/path-variable/{REQUEST_METHOD}/{REQUEST_HEADERS}/{REWRITE_URLS}/{REQUEST_BODY}/{URL}`

This endpoint provides an alternative way to proxy web requests, using path variables. It offers a subset of the functionality compared to other endpoint, and is designed to manipulate the request sent to the target website when you have no better choices.

> [!NOTE]  
> This is **NOT** the recomended way to use Fluid-Proxy, [Using Query Params](Using-Query-Params) approach should cover almost any use case and is less prone to errors.

If you still find the path variable approach more suitable for your specific use case, in the following sections, we’ll explore each path variable in detail, providing a description and example usage for each one.

> [!NOTE]  
> This endpoint can be invoked with any method (`GET`,`DELETE`,`OPTIONS`...) and by default will use the same method to request the proxied url. To change this behaviour, you can use the `REQUEST_METHOD` variable.

> [!IMPORTANT]  
> Path variables **MUST** be UrlEncoded to avoid disasters, see examples.
***

### Variables
> [!NOTE]  
> You can omit a path variable by leaving it blank, E.g. `/path-variable/GET//true//http%3A%2F%2Fexample.com`.

| Path Variable | Description | Example | UrlEncoded Example |
| :-- | :-- | :-- | :-- |
| `URL` | The url to fetch | `http://example.com` | `http%3A%2F%2Fexample.com` |
| `REQUEST_HEADERS` | Every key-value pair within this object will be sent to the proxed URL while fetching. |`{"referer":"http://example.com/","foo":"bar"}` | `%7B%22referer%22%3A%22http%3A%2F%2Fexample.com%22%2C%22foo%22%3A%22bar%22%7D` | 
| `REQUEST_BODY` | This object will be sent as it is to the proxed URL as the request body while fetching. |`{"foo":"bar"}` | `%7B%22foo%22%3A%22bar%22%7D` | 
| `REQUEST_METHOD` | The method to use for the request, can be `GET`, `POST`, `PUT`, `PATCH`, `DELETE` or `OPTIONS`. Any non-standard method should also be fine. |`GET` | `GET` | 
| `REWRITE_URLS` | When enabled, will edit the fetched response body and rewrite any relative URL to a full proxied URL. For example `<link href="/css/style.css">` would be modified to `<link href="http://proxy:3000/http://example.com/css/style.css">`.|`true` | `true` | 

## Sample Call
```
curl --location --globoff 'localhost:3000/path-variable/'\
'POST/'\
'%7B%22foo%22%3A%22bar%22%7D/'\
'true/'\
'%7B%22bar%22%3A%22foo%22%7D/'\
'http%3A%2F%2Fexample.com'
```
Will make a `POST` request to https://example.com/ with a `foo: bar` header and a `{"bar":"foo"}` body. Any url inside the response body will be rewrited to point to fluid-proxy.
