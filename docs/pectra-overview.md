---
title: "Overview"
slug: pectra-overview
---

# Overview



On May 7, 2025, the major Pectra upgrade to the Ethereum network was carried out that brought the following benefits for clients who use ETH or SSV validators.
- Enhanced efficiency and security with validators that can hold more than 32 ETH (up to 2048 ETH)
- Several validators can now be consolidated into one
- Auto-compounded rewards
- Partial top-ups and withdrawals from validators

EMCD has introduced a series of improvements to its staking APIs, enabling clients to take full advantage of the new validator capabilities. These changes include support for both Ethereum and SSV-based validators. [Validator Consolidation](validator-consolidation)[Initial Staking](initial-staking)``[Incremental Staking (Top-ups)](increase-validator-stake)[Partial Withdrawals](partial-withdrawals)| Feature | Description |
| --- | --- |
| Merge multiple validators into one with a single withdrawal address |
| Create | 0x02 | validators in a single transaction (via 3.1 Smart Contract) |
| Increase stake on an existing validator up to 2048 ETH |
| Withdraw tokens in excess of 32 ETH without exiting the validator |

Note that most of these features require updating the validator’s withdrawal credential type from either `0x00 `or `0x01 `to a new `0x02 `-type withdrawal credential.
## SSV Validator Support under Pectra

EMCD has extended its SSV staking API to fully support the capabilities introduced with the Ethereum Pectra upgrade. This ensures that clients using the SSV network can benefit from the same validator enhancements as native Ethereum staking users.

All SSV staking methods now align with the Ethereum Staking API to offer consistent workflows, regardless of your validator backend. Key updates:
- **Unified flow **. Most operations, except validator setup, use the same API methods for both Ethereum and SSV validators
- **Simplified validator setup via the 3.1 Smart Contract **. SSV validator creation flow now supports `0x02 `withdrawal credentials

## Backward Compatibility

All changes are backward compatible with the current `0x01 `validator flow and allow seamless migration to the `0x02 `type of withdrawal credentials for enhanced functionality.
- Clients currently using the `0x01 `validator setup can continue without changes, as well as create new `0x01 `validators as before
- All existing methods remain supported
- New functionality is exposed via new API methods or optional parameters in existing methods

This ensures a seamless upgrade path without breaking changes.
## Next Steps

To get started with the new Pectra-enabled features, we recommend following the next steps:
- **Review the API overview table **below to learn which methods support new features.
- **Select the relevant flows **based on your validator type (Ethereum or SSV) and your use case.
- **Test in the Hoodi testnet **environment.
- **Refer to the example section **for complete cURL samples and expected responses.
- **Reach out to our team **if you need help integrating or have specific questions:
📧 [[[email protected]]](/cdn-cgi/l/email-protection#76050306061904023606440658190411)
[Validator Consolidation](validator-consolidation)``[Initial Staking](initial-staking)``[Incremental Staking (Top-ups)](increase-validator-stake)[Partial Withdrawal](partial-withdrawals)``| Use Case | API Type | SSV Support | Compatibility |
| --- | --- | --- | --- |
| and upgrade to | 0x02 | New | Same method | Compatible |
| Updated | Updated for | 0x02 | support | Compatible |
| New | Same method | Compatible |
| New | Same method | Requires | 0x02 | type of withdrawal credentials |
| Full Withdrawal | Unchanged | Unchanged | Compatible |

**Updated about 3 hours ago
---
What’s Next
- [Validator Consolidation](/docs/validator-consolidation)
- [New Validator Creation](/docs/new-validator-creation)
- [Staking API reference](https://docs.emcd.io/reference/eth-nodes-request-create#/)
