# Configuration

Fluid Proxy is configured via environment variables. All settings have sensible defaults and are optional.

***

### Server

| Variable | Description | Default |
| :-- | :-- | :-- |
| `PORT` | The port the server listens on. | `3000` |
| `CACHE_DURATION` | Duration for caching proxy responses (apicache format). | `10 hours` |

### Rate Limiting

| Variable | Description | Default |
| :-- | :-- | :-- |
| `RATE_LIMIT_WINDOW_MS` | Time window for rate limiting in milliseconds. | `60000` (1 minute) |
| `RATE_LIMIT_MAX` | Maximum number of requests per window per IP. | `100` |

### Input Limits

| Variable | Description | Default |
| :-- | :-- | :-- |
| `BODY_SIZE_LIMIT` | Maximum request body size (express format, e.g. `1mb`, `500kb`). | `1mb` |
| `PARAMETER_LIMIT` | Maximum number of URL-encoded parameters. | `100` |

### URL Filtering (SSRF Protection)

Fluid Proxy validates all target URLs before fetching to prevent Server-Side Request Forgery attacks.

| Variable | Description | Default |
| :-- | :-- | :-- |
| `URL_FILTER_MODE` | Filter mode: `blacklist` (block matching) or `whitelist` (allow only matching). | `blacklist` |
| `URL_FILTER_LIST` | Comma-separated list of hostnames, IPs, or CIDR ranges to filter. In blacklist mode, these are merged with the default private IP ranges. In whitelist mode, only these entries are allowed. | _(empty)_ |

**Default blacklisted ranges** (always active in blacklist mode):
- `127.0.0.0/8` (loopback)
- `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (private networks)
- `169.254.0.0/16` (link-local / cloud metadata)
- `0.0.0.0/8`
- `::1`, `fc00::/7`, `fe80::/10` (IPv6 equivalents)

### Regex Replace Safety

The regex replace feature includes multiple safety layers to prevent ReDoS attacks.

| Variable | Description | Default |
| :-- | :-- | :-- |
| `REGEX_TIMEOUT_MS` | Maximum time in milliseconds for a regex replace operation before it is terminated. | `100` |
| `REGEX_MAX_PATTERN_LENGTH` | Maximum allowed length for a regex pattern. | `256` |
| `REGEX_MAX_SOURCE_LENGTH` | Maximum allowed length of the source string for regex replace. | `500000` |

### Docker Compose Example

```yaml
version: '3'
services:
  fluid-proxy:
    image: fluid-proxy
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - CACHE_DURATION=10 hours
      - RATE_LIMIT_WINDOW_MS=60000
      - RATE_LIMIT_MAX=200
      - BODY_SIZE_LIMIT=2mb
      - URL_FILTER_MODE=blacklist
      - REGEX_TIMEOUT_MS=100
```
