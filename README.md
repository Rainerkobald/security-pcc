# Private Cloud Compute

This source code accompanies the Private Cloud Compute (PCC) [Security Guide](https://security.apple.com/documentation/private-cloud-compute/).

## About The Source Code

The source code in this repository includes components of PCC that implement security mechanisms and apply privacy policies. We provide this code to allow researchers and interested individuals to independently verify PCC's security and privacy characteristics and functionality.

## Getting Started

### Clone this repository

```bash
git clone https://github.com/apple/security-pcc.git
```

### Contributions

The publication of this code is intended for security research and verification purposes only. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for more information.

## Contact

To report security issues with this code, please use the instructions [at this page](https://support.apple.com/en-us/102549).


## Error Handling

All API errors return a consistent JSON shape.

```json
{
  "error": {
    "code": "ITEM_NOT_FOUND",
    "message": "Item 42 does not exist",
    "details": { "itemId": 42 },
    "requestId": "req-a1b2c3d4"
  }
}
```

### HTTP Status Mapping
| Status | Code | Meaning |
|--------|------|---------|
| 400 | VALIDATION_ERROR | Bad request body |
| 401 | UNAUTHORIZED | Missing/invalid token |
| 403 | FORBIDDEN | No permission |
| 404 | NOT_FOUND | Resource missing |
| 409 | CONFLICT | Duplicate/state conflict |
| 422 | UNPROCESSABLE | Semantic validation failed |
| 429 | RATE_LIMITED | Too many requests |
| 500 | INTERNAL_ERROR | Server-side failure |


## Connection Pool

security-pcc uses HikariCP — the fastest JDBC pool on the JVM.

### Production Settings
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20           # CPU-cores * 2 + disk
      minimum-idle: 5
      connection-timeout: 30000       # 30s
      idle-timeout: 600000           # 10min
      max-lifetime: 1800000          # 30min (must be < DB connection limit)
      leak-detection-threshold: 60000 # Log if connection held > 60s
```

### Sizing Formula
```
max-pool-size = ((cpu-count * 2) + effective-disk-count)
# For 8 cores with SSD → 8*2 + 4 = 20
```

### Monitor
- `hikaricp_connections_active` — should stay below max
- `hikaricp_connections_pending` — growing = pool too small
