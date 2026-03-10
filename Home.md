# Welcome to the Fluid Proxy Wiki
Fluid Proxy is a versatile HTTP/HTTPS proxy docker container built with Node.js.
It's designed to manipulate web requests and responses dynamically, making it a powerful tool for all your online endeavors.

## Security
Fluid Proxy includes built-in protections against common abuse vectors:
- **SSRF Protection** — Target URLs are validated against private/reserved IP ranges by default. Configurable whitelist/blacklist mode.
- **Rate Limiting** — Requests are rate-limited per IP to prevent abuse. Configurable window and limits.
- **Input Size Limits** — Request body size and parameter count are limited to prevent memory exhaustion.
- **ReDoS Protection** — User-supplied regex patterns are statically analyzed for safety and executed in isolated worker threads with timeouts.

See the [Configuration](Configuration) page for details on all environment variables.
