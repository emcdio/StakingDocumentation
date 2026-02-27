# EMCD Staking Platform - API Documentation

Enterprise-grade staking infrastructure for institutions, exchanges, and wallets.

## 🚀 Quick Links

- **[Platform Overview](01-overview.md)** - Learn about EMCD Staking Platform
- **[Authentication](02-authentication.md)** - Get your API credentials
- **[Quick Start Guide](03-get-started.md)** - Make your first API call in 5 minutes
- **[API Reference](#api-reference)** - Complete endpoint documentation

## 📚 Documentation Structure

### Getting Started
1. [Platform Overview](01-overview.md) - Introduction to EMCD Staking
2. [Authentication](02-authentication.md) - API authentication and security
3. [Quick Start](03-get-started.md) - Your first API integration
4. [Networks Supported](networks-supported.md) - 20+ blockchain networks
5. [Planning Guide](planning-considerations.md) - Integration planning

### Products & APIs

#### Unified Staking API (Recommended)
Multi-chain staking through a single, unified interface.

- [Unified API Overview](unified-api-overview.md)
- [Getting Started](unified-api-getting-started.md)
- [Supported Networks](unified-api-networks.md)
- [Transaction Signing](unified-api-signing-transaction.md)

**Network-Specific Guides:**
- [Ethereum](unified-api-ethereum.md)
- [Solana](unified-api-solana.md)
- [Polygon](unified-api-polygon.md)
- [Cosmos](unified-api-cosmos.md)
- [Polkadot](unified-api-polkadot.md)
- [And 15+ more...](unified-api-networks.md)

#### Direct Staking API
Chain-specific staking with advanced control.

- [Staking API Overview](staking-overview.md)
- [Supported Networks](networks-supported-staking-api.md)

**Popular Chains:**
- **Ethereum**: [Overview](overview-eth.md) | [Withdrawal](withdrawal-eth.md) | [Signing](signing-transaction-eth.md)
- **Solana**: [Overview](overview-solana.md) | [Withdrawal](withdrawal-solana.md) | [Signing](signing-transaction-solana.md)
- **Polygon**: [Overview](overview-polygon.md) | [Withdrawal](withdrawal-polygon.md) | [Signing](signing-transaction-polygon.md)
- **Cosmos**: [Overview](overview-cosmos.md) | [Withdrawal](withdrawal-cosmos.md) | [Signing](signing-transaction-cosmos.md)

[View all supported networks →](networks-supported-staking-api.md)

#### Restaking API
Maximize yields through restaking.

- [Restaking Overview](restaking-overview.md)
- [Ethereum Restaking](restaking-eth.md)
- [Withdrawal Process](withdrawal-restaking.md)

#### DVT Staking (Distributed Validator Technology)
Institutional-grade validation with enhanced security.

- [DVT Overview](overview-dvt-solutions.md)
- [SSV Network v1.0](ssv-10-overview.md) - [Getting Started](getting-started-ssv-10.md)
- [SSV Network v3.1](ssv-31-overview.md) - [Getting Started](getting-started-ssv-31.md)
- [Hardware Wallet Support](getting-started-ssv-trezor.md) (Trezor)

#### Pooled Staking API
Staking pools for smaller delegations.

- [Pooled Staking Overview](pooled-staking-overview.md)
- [Getting Started](pooled-staking-getting-started.md)
- [Withdrawal](withdrawal.md)
- [Transaction Signing](pooled-staking-signing-transaction.md)

#### Analytics & Data API
Real-time analytics and historical data.

- [Data API Overview](overview.md)
- [Supported Networks](networks-supported-data-api.md)
- [Getting Started](getting-started-data-api.md)
- [Network Data](network.md)
- [Validator Data](validator.md)
- [Delegator Data](data-delegator.md)

#### SDKs

**Staking SDK**
- [SDK Overview](staking-sdk.md)
- [StakingApiClient](staking-sdk-stakingapiclient.md)
- [Solana Methods](staking-sdk-solana-deactivate.md)

**Signer SDK**
- [Signer SDK Overview](signer-sdk-overview.md)
- [Getting Started](signer-sdk-getting-started.md)

### Network Guides

#### Ethereum Ecosystem
- [Ethereum Overview](overview-eth.md)
- [Ethereum Staking Guide](ethereum-staking-a-comprehensive-guide.md)
- [Pectra Upgrade](pectra-overview.md)
- [Validator Consolidation](validator-consolidation.md)
- [Initial Staking](initial-staking.md)
- [Incremental Staking](incremental-staking-tops-up.md)
- [Partial Withdrawals](partial-withdrawals.md)

#### Layer 2 Networks
- [Polygon](overview-polygon.md)
- [Arbitrum](unified-api-polygon.md)

#### Solana Ecosystem
- [Solana Overview](overview-solana.md)
- [Solana Unified API](unified-api-solana.md)

#### Cosmos Ecosystem
- [Cosmos Hub](overview-cosmos.md)
- [Osmosis](overview-osmosis.md)
- [Celestia](overview-celestia.md)
- [Babylon](overview-babylon.md)
- [Sei Network](overview-sei.md)

#### Polkadot Ecosystem
- [Polkadot Overview](overview-polkadot.md)
- [Offline Signing](signing-transaction-offline-polkadot.md)

#### Other Networks
- [Aptos](overview-aptos.md)
- [Sui](overview-sui.md)
- [Near](unified-api-near.md)
- [Tezos](unified-api-tezos.md)
- [Cardano](unified-api-cardano.md)
- [TON](overview-ton.md)
- [Tron](overview-tron.md)
- [Avail](overview-avail.md)
- [Story Protocol](overview-story.md)
- [Monad](overview-monad.md)
- [Hyperliquid](overview-hyperliquid.md)
- [The Graph](unified-api-the-graph.md)
- [dYdX](dydx.md)

### Advanced Topics

#### Staking Strategies
- [Direct Staking](direct-staking.md)
- [Unlimited Unified API](unlimited-unified-api.md)

#### AI & Automation
- [AI Tools Overview](overview-ai.md)
- [MCP Integration](mcp.md)
- [LLM Documentation](llms.md)

### Support & Resources

- [FAQ](faq.md) - Frequently asked questions
- [Contacts](contacts.md) - Get in touch with our team

## 🔗 API Endpoints

### Production
```
https://api.emcd.io
```

### Test Environment
```
https://api-test.emcd.io
```

## 🔐 Authentication

All API requests require authentication using JWT bearer tokens:

```bash
curl --request GET \
  --url https://api.emcd.io/api/v1/networks \
  --header 'Authorization: Bearer YOUR_API_TOKEN'
```

Get your API token: [Authentication Guide](02-authentication.md)

## 📖 Quick Examples

### Example 1: List Supported Networks

```bash
curl --request GET \
  --url https://api.emcd.io/api/v1/unified/networks \
  --header 'Authorization: Bearer YOUR_TOKEN'
```

### Example 2: Create Stake Transaction

```bash
curl --request POST \
  --url https://api.emcd.io/api/v1/unified/staking/stake \
  --header 'Authorization: Bearer YOUR_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "chain": "ethereum",
    "network": "mainnet",
    "stakerAddress": "0x1234...",
    "amount": "32000000000000000000"
  }'
```

### Example 3: Check Staking Rewards

```bash
curl --request GET \
  --url https://api.emcd.io/api/v1/analytics/rewards?network=ethereum&address=0x1234 \
  --header 'Authorization: Bearer YOUR_TOKEN'
```

## 🌐 Supported Networks

EMCD Staking Platform supports 20+ blockchain networks:

| Network | Staking | Restaking | DVT | Data API |
|---------|---------|-----------|-----|----------|
| Ethereum | ✅ | ✅ | ✅ | ✅ |
| Solana | ✅ | - | - | ✅ |
| Polygon | ✅ | - | - | ✅ |
| Cosmos | ✅ | - | - | ✅ |
| Polkadot | ✅ | - | - | ✅ |
| Aptos | ✅ | - | - | - |
| Sui | ✅ | - | - | - |
| Near | ✅ | - | - | - |
| Cardano | ✅ | - | - | - |
| And 11+ more... | | | | |

[View complete network list →](networks-supported.md)

## 💡 Use Cases

### For Crypto Exchanges
Build institutional staking services on your platform without managing infrastructure.

### For Wallets
Add native staking support for 20+ networks with a single integration.

### For Institutions
Manage large-scale staking operations with enterprise-grade security and compliance.

### For DeFi Platforms
Integrate staking as a yield source for your DeFi protocols.

## 📞 Support

- **Email**: [email protected]
- **Documentation**: https://docs.emcd.io
- **Status Page**: https://status.emcd.io
- **Response Time**: 24 hours (Enterprise: 4 hours)

## 🔄 API Versioning

Current API Version: `v1`

All endpoints are versioned: `/api/v1/...`

We maintain backward compatibility and provide advance notice of breaking changes.

## 📝 License

This documentation is © 2024 EMCD. All rights reserved.

API usage subject to [Terms of Service](https://emcd.io/terms) and [Privacy Policy](https://emcd.io/privacy).

---

**Ready to start building?**

👉 [Quick Start Guide](03-get-started.md) - Get started in 5 minutes

👉 [Get API Access](02-authentication.md) - Request your credentials

👉 [View API Reference](#) - Complete endpoint documentation
