---
title: "Authentication"
slug: authentication
---

# Authentication

## Getting Your API Token

EMCD Staking Platform APIs use bearer JSON Web Token (JWT) authentication. Each client is assigned a unique authentication token for secure access to our services.

### Request API Access

To obtain your authentication token:

1. **Contact our team** at [email protected]
2. **Provide your company information**:
   - Company name and website
   - Intended use case
   - Expected API usage volume
   - Technical contact information

3. **Receive your credentials** via secure email within 24 business hours

You will receive:
- Production API token
- Test environment token
- Client ID for tracking and support

### Using Your Token

Include your authentication token in the `Authorization` header of every API request:

```http
Authorization: Bearer <your_token_here>
```

### Complete Request Example

```bash
curl --request GET \
  --url https://api.emcd.io/api/v1/staking/networks \
  --header 'accept: application/json' \
  --header 'authorization: Bearer YOUR_API_TOKEN'
```

## API Endpoints

### Production Environment
```
https://api.emcd.io
```

Use this endpoint for live transactions and real fund management.

### Test Environment
```
https://api-test.emcd.io
```

Use this endpoint for development and testing. Test environment uses testnet networks (Goerli, Westend, etc.) and requires test tokens, not real funds.

## Token Security Best Practices

### Protect Your Token
- **Never commit tokens to version control** - Use environment variables or secure vaults
- **Rotate tokens regularly** - Contact support to generate new tokens periodically
- **Use different tokens per environment** - Separate tokens for dev, staging, and production
- **Monitor token usage** - Check API logs for unauthorized access

### Environment Variables
Store your token securely using environment variables:

**Linux/MacOS:**
```bash
export EMCD_API_TOKEN="your_token_here"
```

**Windows:**
```cmd
set EMCD_API_TOKEN=your_token_here
```

**.env file (for local development):**
```env
EMCD_API_TOKEN=your_token_here
EMCD_API_URL=https://api.emcd.io
```

## Rate Limits

All API endpoints are subject to rate limiting to ensure fair usage and system stability.

### Default Limits
- **Standard Plan**: 100 requests per minute
- **Business Plan**: 300 requests per minute
- **Enterprise Plan**: Custom limits available

### Rate Limit Headers
Response headers include rate limit information:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

### Handling Rate Limits
If you exceed the rate limit, you'll receive a `429 Too Many Requests` response:

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Please retry after 60 seconds.",
    "retryAfter": 60
  }
}
```

**Best Practice**: Implement exponential backoff when handling rate limit errors.

## IP Whitelisting (Enterprise)

Enterprise clients can optionally restrict API access to specific IP addresses.

To enable IP whitelisting:
1. Contact [email protected]
2. Provide list of IP addresses or CIDR ranges
3. We'll configure the whitelist within 24 hours

**Note**: Whitelisting may complicate development workflows. Consider using separate tokens for production vs. development.

## Token Scopes (Coming Soon)

Future releases will support fine-grained token scopes for enhanced security:

- `staking:read` - Read staking data only
- `staking:write` - Create and manage stakes
- `analytics:read` - Access analytics endpoints
- `admin` - Full administrative access

## Troubleshooting

### Invalid Token Error
```json
{
  "error": {
    "code": "invalid_token",
    "message": "The provided authentication token is invalid or expired."
  }
}
```

**Solutions**:
- Verify you're using the correct token
- Check for extra spaces or characters
- Ensure token hasn't been revoked
- Contact support if issue persists

### Token Expired Error
```json
{
  "error": {
    "code": "token_expired",
    "message": "Your authentication token has expired. Please contact support for a new token."
  }
}
```

**Solution**: Contact [email protected] to receive a new token.

### Unauthorized Network Access
```json
{
  "error": {
    "code": "unauthorized_network",
    "message": "Your token does not have access to this network. Please contact support to upgrade your plan."
  }
}
```

**Solution**: Some networks are only available on specific plans. Contact sales to upgrade.

## Token Rotation

For security, we recommend rotating tokens every 90 days.

To rotate your token:
1. Email [email protected] with subject "Token Rotation Request"
2. Receive new token via secure email
3. Update your applications with new token
4. Verify new token works in test environment
5. Deploy to production
6. Confirm old token can be revoked

We provide a 7-day grace period where both old and new tokens will work, allowing for smooth migration.

## Multi-User Access (Enterprise)

Enterprise clients can request multiple API tokens for different team members or services:

- **Per-developer tokens** - Individual tokens for tracking usage
- **Service tokens** - Dedicated tokens for specific applications
- **Read-only tokens** - Tokens with limited permissions for monitoring

Contact our enterprise sales team to set up multi-user access.

## Support

If you have issues with authentication or need a new token:

- **Email**: [email protected]
- **Response Time**: Within 24 business hours
- **Emergency Support**: Available for Enterprise clients

---

**Next Steps**: Once you have your authentication token, proceed to the [Quick Start Guide](get-started.md) to make your first API call.
