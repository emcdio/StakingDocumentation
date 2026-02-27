---
title: "Getting Started"
slug: unified-api-getting-started
---

# Getting Started

@layer utilities {
 .readme-tailwind .border {
 border-style: var(--tw-border-style);
 border-width: 1px;
 }
}
@property --tw-border-style {
 syntax: "*";
 inherits: false;
 initial-value: solid;
}
@layer properties {
 @supports ((-webkit-hyphens: none) and (not (margin-trim: inline))) or ((-moz-orient: inline) and (not (color:rgb(from red r g b)))) {
 .readme-tailwind *, .readme-tailwind ::before, .readme-tailwind ::after, .readme-tailwind ::backdrop {
 --tw-border-style: solid;
 }
 }
}

The Unified API is designed to simplify and standardize interactions across all supported networks. For both staking and unstaking, the process follows a consistent and straightforward flow, ensuring seamless integration for all networks.
> 📘

This article describes how the Unified API process works in general.

To see the detailed staking guides for specific chains and networks, refer to the [Networks Supported](unified-api-networks)section.
---

Each network integration supports three key operations:
- `stake `: Initiate a staking transaction to delegate the assets
- `unstake `: Initiate an unstaking transaction, beginning the process of withdrawing the assets
- `withdraw `: Complete the process by withdrawing the unstaked assets to the wallet

For each operation, the Unified API returns an unsigned transaction. Thus, the common flow consists of the following steps:
- **Transaction Preparation **: The API generates a raw unsigned transaction for `stake `, `unstake `, or `withdraw `operation.
- **Transaction Signing **: The user signs the transaction using the preferred method of signing. EMCD also provides separate, detailed transaction signing instructions for various networks.
- **Transaction Broadcasting **: The user uses the Unified API’s dedicated `broadcast `method to submit the signed transaction to the network.

## How it works

Below, a high-level diagram of the process is provided. ![](https://files.readme.io/068b3c57a95b50e0adecf7899882102de1ab2d4d41a4043d466ebd60f9db7b72-Untitled-2024-07-12-0906.svg)
- The user initiates an operation ( `stake `, `unstake `, or `withdraw `) by sending a request to the client system.
- Client system issues a POST request to the Unified API, specifying one of four supported actions: stake, send transaction, unstake, or withdraw.
- The Unified API adapter receives the request, validates the parameters and forwards it to the appropriate network-specific API in the required format.
- The network-specific API processes the request and returns a raw response to the Unified API adapter.
- The Unified API adapter processes the raw response, transforming it into a standardized unified format to ensure consistent structure across all supported networks.

## General flow

**Staking **:
- Create a staking transaction by sending a POST request to [/api/v1/unified/staking/stake/](ref:unified-create-stake-transaction).
- Sign the transaction, using the [chain-specific signing logic](unified-api-signing-transaction).
- Broadcast the signed transaction to the network by sending a POST request to [/api/v1/unified/transaction/broadcast](ref:unified-transaction-send).

**Unstaking **:
- Create an unstaking transaction by sending a POST request to [/api/v1/unified/staking/unstake/](ref:unified-create-unstake-transaction).
- Sign and send the unsigned transaction the same way as for staking flow.
- Create a withdrawal transaction by sending a POST request to [/api/v1/unified/staking/withdraw](ref:unified-create-withdraw-transaction).
- Sign and send the unsigned transaction to the network.

> 📘
#### Note that requests contain network-specific details

While the general process remains consistent, there is the distinction between networks lying in the specific POST request parameters required.

The chain and network mapping table can be found in [Overview](unified-api-overview).

To start using the Unified API, [get an authentication token](authentication)and see the integration guides in the [Networks](unified-api-networks)section.
## What's next?

- [Networks Supported](unified-api-networks)
- [Sign and Send Transaction](unified-api-signing-transaction)
- [Unified API Reference](ref:unified-create-stake-transaction)

