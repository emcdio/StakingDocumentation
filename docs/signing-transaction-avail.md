---
title: "Sign and Broadcast Transaction"
slug: signing-transaction-avail
---

# Sign and Broadcast Transaction



To complete any bonding or withdrawal operation on Avail, sign the unsigned transaction provided by the Staking API and broadcast it to the network.
## 1. Prepare the transaction

Retrieve an unsigned serialized transaction from the relevant API endpoint, e.g., `staking/bond `, `staking/nominate `, `staking/withdraw-unbonded `.
## 2. Sign the transaction

Use the [EMCD Signer SDK](https://docs.emcd.io/docs/signer-sdk-overview)to sign the unsigned data following protocol specific configuration.
## 3. Send the transaction

Broadcast the transaction to the Avail network by sending a POST request to [/api/v1/avail/{network}/transaction/send](ref:avail-transaction-send).

Example request (for `testnet `network): cURL
```
curl --request POST \
 --url https://api.emcd.io/api/v1/avail/testnet/tx/send \
 --header 'accept: application/json' \
 --header 'authorization: Bearer <token>' \
 --header 'content-type: application/json' \
 --data '
 {
 "signedTransaction": "0x450284002c6eca5cdaa3e87d7f8e06d10015bf0508b52d301c8991af113d5cf49a53553f01befdb7fa39c5a995a8d58676a0513d082be"
 }'
```

- `signedTransaction `— signed transaction in hex format.

Example response: JSON
```
{
 "result": {
 "status": "success",
 "blockHash": "0x0628743b05ffb4c9d5ea2144b359af38910f0ae439a685f57d85b50b9481ba3f",
 "blockId": "17168395",
 "extrinsicId": "0xb838911d5a5f965f33b8ee134e1115b5b9902abfc567f0c3050073faf9d3c3e0",
 "transactionHash": "0x450284002c6eca5cdaa3e87d7f8e06d10015bf0508b52d301c8991af113d5cf49a53553f01befdb7fa39c5a995a8d58676a0513d082be",
 "signerAccount": "5H6ryBWChC5w7eaQ4GZjo329sEnhvjetSr6MBEt42mZ5tPw5",
 "createdAt": "2023-08-15T15:07:54.795Z"
 }
}
```

- `staus `— transaction status.
- `blockHash `— block hash in which the transaction was included.
- `blockId `— unique block identifier.
- `extrinsicId `— unique extrinsic identifier.
- `transactionHash `— signed transaction in hex format.
- `signerAccount `— account that signed the transaction.
- `createdAt `— timestamp of the transaction in the ISO 8601 format.

## What's next?

- [Getting Started](staking-avail)
- [Withdrawal](withdrawal-avail)
- [Staking API](ref:avail-transaction-status)reference

**Updated about 4 hours ago
---
[Withdrawal](/docs/withdrawal-avail)[Babylon (BTC)](/docs/babylon)