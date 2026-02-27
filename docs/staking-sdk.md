---
title: "Overview"
slug: staking-sdk
---

# Overview



EMCD Staking SDK is a JavaScript/TypeScript library that provides a typed client for interacting with the EMCD Staking API. Currently, the SDK provides functionality for Solana staking workflows.

The SDK is designed for Node.js (version 20 or higher) and is distributed as an ESM-only package.

The library provides:
- Wrappers to the [EMCD Staking API](staking-api)endpoints.
- Methods for decoding and verifying transactions.
- Testing-only helpers for signing transactions. Note that for production environments, it is recommended to sign transactions via wallet software or hardware wallets or a dedicated signer service.

To start using EMCD.ORGStaking SDK, initialize a ``[StakingApiClient](staking-sdk-stakingapiclient)and use the object corresponding to your network:
- `client.solana `— [Solana](staking-sdk-solana).

More networks will be added in future versions.
## What's next?

- [StakingApiClient](staking-sdk-stakingapiclient)
- [Staking SDK for Solana](staking-sdk-solana)
- [Staking API](ref:solana)reference

