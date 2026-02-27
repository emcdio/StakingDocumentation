---
title: "Overview"
slug: overview-babylon
---

# Overview



Staking API now supports seamless integration with the [Babylon suite of protocols](https://babylonlabs.io/), enabling the following key benefits:
- Ability to lock Bitcoin in a self-custodian vault to initiate the staking process via our API
- Ability to stake Bitcoin on Babylon and more PoS blockchains in the future

The staking process using the Staking API consists of the following steps:
- Create a staking request.
- Sign and send the transaction to the network.

[Get an authentication token](authentication)to start using Staking API.
> 🚧
### Please note

The Babylon mainnet is currently under release and will be [launched in three phases](https://babylonlabs.io/blog/babylon-bitcoin-staking-mainnet-launch-phase-1):
- **Bitcoin locking **: stakers can deposit and lock Bitcoins, but will not receive a reward directly.
- **Bitcoin staking activation **: the [PoS network](overview-baby)is going to be launched.
- **Bitcoin multi-staking activation **: stakers will be able to natively stake the same bitcoins across multiple PoS systems simultaneously and earn multiple staking rewards.

Phase 2 is currently active.

We provide the [https://api.emcd.io](https://api.emcd.io)endpoint for testing and production environments.

For Babylon (BTC), there are several networks available:
- `mainnet `— Babylon main production environment and Bitcoin mainnet (only locking BTC is currently available).
- `testnet `— Babylon testing environment and Bitcoin testnet called sigNet.

## What's next?

- [Getting Started](staking-babylon)
- [Sign and Broadcast Transaction](signing-transaction-babylon)
- [Withdrawal](withdrawal-babylon)
- [Staking API](ref:babylon-stake)reference

