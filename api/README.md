# API Reference

Complete REST API documentation for ServerlessKit.

## Base URL

```
Production: https://api.serverlesskit.com
Staging: https://staging-api.serverlesskit.com
```

## Authentication

All API requests require authentication using API keys:

```bash
curl -H "Authorization: Bearer sk_test_..." \
     -H "X-Workspace-ID: ws_..." \
     https://api.serverlesskit.com/v1/connectors
```

## API Endpoints

### Authentication
- `POST /v1/auth/verify` - Verify API key
- `GET /v1/auth/user` - Get user information
- `POST /v1/auth/refresh` - Refresh API token

### Connectors
- `GET /v1/connectors` - List available connectors
- `POST /v1/connectors/{id}/install` - Install connector
- `GET /v1/connectors/{id}/status` - Get connector status

### Billing
- `GET /v1/billing/usage` - Get usage metrics
- `GET /v1/billing/subscription` - Get subscription info
- `POST /v1/billing/track-usage` - Track custom usage

## Response Format

All API responses follow this format:

```json
{
  "success": true,
  "data": {
    // Response data
  },
  "meta": {
    "request_id": "req_...",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

## Rate Limiting

API endpoints are rate limited with headers included in responses:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```