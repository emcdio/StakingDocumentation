---
title: "Sign and Broadcast Transaction"
slug: signing-transaction-story
---

# Sign and Broadcast Transaction



To complete any staking or withdrawal operation on Story Protocol, sign the unsigned transaction provided by the Staking API and broadcast it to the network.
## 1. Prepare the transaction

Obtain the `unsignedTransaction `object provided by a transaction builder or the relevant Staking API endpoint, e.g., `/staking/stake `or `/staking/withdraw `.
## 2. Sign the transaction

Use the [EMCD Signer SDK](https://docs.emcd.io/docs/signer-sdk-overview)to sign the unsigned data following protocol specific configuration.
## 3. Send the transaction

Send the signed transaction to the Story network by making a POST request to [/api/v1/story/{network}/tx/send](ref:story-transaction-send).

Example request (for `aeneid `network): cURL
```
curl --request POST \
 --url https://api-test.emcd.io/api/v1/story/aeneid/tx/send \
 --header 'Authorization: Bearer <token>' \
 --header 'Content-Type: application/json' \
 --data '{
 "signedTransaction": "<hex_signed_tx>"
 }'
```

- `signedTransaction `— signed transaction in the hexadecimal format.

Example response: JSON
```
{
 "result": {
 "transactionId": "0xadcba25d1bcedaa2fd17ff5db6b45d5e7060cf3a3c17e263feebf7b460f742c9",
 "signerAccounts": [
 "0x3202B5B0602274197CcB22B8c02CEC9539990c7c"
 ],
 "createdAt": "2025-07-22T14:08:23.456Z"
 }
}
```

- `transactionId `— hash of the transaction included in the Story Protocol chain.
- `signerAccounts `— list of account addresses that signed the transaction.
- `createdAt `— timestamp of the transaction in the ISO 8601 format.

## What's next?

- [Getting Started](staking-story)
- [Withdrawal](withdrawal-story)
- [Staking API](ref:story-protocol)reference

**Updated about 4 hours ago
---
[Withdrawal](/docs/withdrawal-story)[TON](/docs/ton)