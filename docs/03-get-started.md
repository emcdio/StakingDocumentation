---
title: "Quick Start Guide"
slug: get-started
---

# Quick Start Guide

Start integrating EMCD's staking capabilities into your platform in minutes. This guide will help you set up your environment and make your first API call.

## Prerequisites

Before you begin, ensure you have:
- ✅ An EMCD API token ([Get one here](authentication.md))
- ✅ Basic understanding of REST APIs
- ✅ A tool for making HTTP requests (curl, Postman, or your preferred language SDK)

## Quick Setup

### Step 1: Get API Access

To get started with our APIs, you'll need to obtain authentication credentials. Visit our [Authentication Guide](authentication.md) for detailed instructions.

**Quick summary:**
1. Email [email protected]
2. Receive your API token within 24 hours
3. You're ready to start!

### Step 2: Choose Your Environment

**Production API endpoint:**
```
https://api.emcd.io
```
Use for live transactions with real funds.

**Test environment endpoint:**
```
https://api-test.emcd.io
```
Use for development and testing (no real funds required).

### Step 3: Make Your First API Call

Try creating your first stake transaction using the Unified API (test environment, no funds required):

```bash
curl --request POST \
  --url https://api-test.emcd.io/api/v1/unified/staking/stake \
  --header 'accept: application/json' \
  --header 'authorization: Bearer YOUR_API_TOKEN' \
  --header 'content-type: application/json' \
  --data '{
    "chain": "polkadot",
    "network": "westend",
    "stakerAddress": "5FU44bZkd8iza8Sw8xS9QeRamsj9MpcBiwvLBReVDLBmd25q",
    "amount": 1
  }'
```

**Expected Response:**
```json
{
  "result": {
    "transactionId": "abc123...",
    "unsignedTransaction": "0x1234...",
    "status": "pending_signature",
    "network": "westend",
    "amount": "1000000000000",
    "estimatedRewards": "0.15"
  }
}
```

This returns an unsigned transaction that you can review without committing any funds.

## Integration Steps

### 1. Authentication Setup

✅ Follow our [Authentication Guide](authentication.md) to get your API token
✅ Use JWT authentication for all API calls
✅ Include token in Authorization header

**Example:**
```http
Authorization: Bearer YOUR_API_TOKEN
```

### 2. Choose Your Product

Select the API that best fits your use case:

#### **Unified Staking API** (Recommended for most users)
Start here for multi-chain integration. Single API for all supported networks.

```bash
# Check available networks
curl --request GET \
  --url https://api.emcd.io/api/v1/unified/networks \
  --header 'authorization: Bearer YOUR_API_TOKEN'
```

[→ View Unified API Documentation](unified-api-overview.md)

#### **Direct Staking API**
Chain-specific staking operations with advanced control.

```bash
# Example: Ethereum staking
curl --request POST \
  --url https://api.emcd.io/api/v1/ethereum/staking/stake \
  --header 'authorization: Bearer YOUR_API_TOKEN' \
  --data '{"amount": "32000000000000000000"}'
```

[→ View Staking API Documentation](staking-api-overview.md)

#### **Restaking API**
Enhanced yield through restaking capabilities.

```bash
# Check restaking opportunities
curl --request GET \
  --url https://api.emcd.io/api/v1/restaking/opportunities \
  --header 'authorization: Bearer YOUR_API_TOKEN'
```

[→ View Restaking API Documentation](restaking-overview.md)

#### **DVT Staking API**
Distributed Validator Technology for institutional clients.

[→ View DVT Documentation](dvt-overview.md)

#### **Analytics & Data API**
Access historical data and real-time analytics.

```bash
# Get validator performance
curl --request GET \
  --url https://api.emcd.io/api/v1/analytics/validator/performance \
  --header 'authorization: Bearer YOUR_API_TOKEN'
```

[→ View Data API Documentation](data-api-overview.md)

### 3. Test Your Integration

#### Use Test Networks
Always start with test networks to avoid risking real funds:

| Production Network | Test Network |
|-------------------|--------------|
| Ethereum Mainnet | Goerli/Sepolia |
| Polkadot | Westend |
| Cosmos Hub | Theta Testnet |
| Solana | Devnet |

#### Validate Responses
Ensure your application handles all response types:

**Success Response:**
```json
{
  "result": { /* ... */ },
  "error": null
}
```

**Error Response:**
```json
{
  "result": null,
  "error": {
    "code": "invalid_amount",
    "message": "Amount must be greater than minimum stake"
  }
}
```

#### Monitor Rate Limits
Check response headers for rate limit information:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

### 4. Go Live

When ready for production:

✅ Switch to production endpoint: `https://api.emcd.io`
✅ Use production API token
✅ Configure network-specific parameters
✅ Set up monitoring and alerts
✅ Implement error handling and retry logic

## Example Workflows

### Workflow 1: Simple Staking

```javascript
// 1. Check available networks
const networks = await fetch('https://api.emcd.io/api/v1/unified/networks', {
  headers: { 'Authorization': 'Bearer YOUR_TOKEN' }
});

// 2. Create stake transaction
const stake = await fetch('https://api.emcd.io/api/v1/unified/staking/stake', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    chain: 'ethereum',
    network: 'mainnet',
    amount: '32000000000000000000' // 32 ETH in wei
  })
});

// 3. Sign transaction (using your wallet)
const signed = await signTransaction(stake.unsignedTransaction);

// 4. Broadcast transaction
const result = await fetch('https://api.emcd.io/api/v1/unified/staking/broadcast', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    signedTransaction: signed
  })
});
```

### Workflow 2: Monitor Rewards

```python
import requests

# Get staking rewards for an address
response = requests.get(
    'https://api.emcd.io/api/v1/analytics/rewards',
    headers={'Authorization': 'Bearer YOUR_TOKEN'},
    params={
        'network': 'ethereum',
        'address': '0x1234...',
        'from': '2024-01-01',
        'to': '2024-01-31'
    }
)

rewards = response.json()['result']
print(f"Total rewards: {rewards['total']}")
print(f"APY: {rewards['apy']}%")
```

### Workflow 3: Automated Unstaking

```bash
# Check withdrawal status
curl --request GET \
  --url "https://api.emcd.io/api/v1/ethereum/withdrawal/status?address=0x1234" \
  --header "authorization: Bearer YOUR_TOKEN"

# Initiate withdrawal
curl --request POST \
  --url https://api.emcd.io/api/v1/ethereum/withdrawal/initiate \
  --header "authorization: Bearer YOUR_TOKEN" \
  --header "content-type: application/json" \
  --data '{
    "validatorIndex": "12345",
    "amount": "32000000000000000000"
  }'
```

## Code Examples & SDKs

Looking for implementation examples? We provide:

### Official SDKs (Coming Soon)
- JavaScript/TypeScript SDK
- Python SDK
- Go SDK
- Ruby SDK

### Code Samples
Browse ready-to-use code samples:
- [GitHub Repository](https://github.com/emcd/staking-examples)
- [Integration Examples](examples-overview.md)
- [Common Patterns](best-practices.md)

## Testing Checklist

Before going to production, ensure you've tested:

- [ ] Authentication with both valid and invalid tokens
- [ ] Creating stake transactions
- [ ] Querying stake status
- [ ] Handling API errors
- [ ] Rate limit handling
- [ ] Network-specific edge cases
- [ ] Withdrawal flows
- [ ] Reward calculations

## Support & Resources

### Documentation
- [API Reference](api-reference.md) - Complete endpoint documentation
- [Network Guides](networks-overview.md) - Network-specific information
- [Best Practices](best-practices.md) - Production-ready patterns

### Community
- [Discord](https://discord.gg/emcd) - Join our developer community
- [GitHub](https://github.com/emcd/staking-api) - Code examples and SDKs
- [Status Page](https://status.emcd.io) - Monitor API uptime

### Support
- **Email**: [email protected]
- **Response Time**: 24 hours (Enterprise: 4 hours)
- **Documentation**: https://docs.emcd.io

## Next Steps

Now that you've completed the quick start:

1. **[Explore the Unified API](unified-api-overview.md)** - Most popular choice for multi-chain staking
2. **[View Supported Networks](networks-supported.md)** - See all 20+ supported blockchains
3. **[Read Best Practices](best-practices.md)** - Production-ready implementation patterns
4. **[Check API Reference](api-reference.md)** - Detailed endpoint documentation

---

**Need help?** Contact our team at [email protected] or join our [Discord community](https://discord.gg/emcd).
