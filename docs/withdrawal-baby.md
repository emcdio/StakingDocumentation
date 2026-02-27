---
title: "Withdrawal"
slug: withdrawal-baby
---

# Withdrawal



The withdrawal process in the Babylon Genesis network using the Staking API can be done in a few steps:
- Create an unstaking request.
- Sign and send the transaction to the network.

## 1. Create unstaking request

-

Send a POST request to [/api/v1/babylon/{network}/staking/unstake](ref:create-babylon-unstake-transaction).

Example request (for `babylon-testnet `network): cURL
```
curl --request POST \
 --url https://api-test.emcd.io/api/v1/babylon/babylon-testnet/staking/unstake \
 --header 'accept: application/json' \
 --header 'authorization: Bearer <token>' \
 --header 'content-type: application/json' \
 --data '
 {
 "stashAccountAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "memo": "This is your memo message",
 "amount": 0.0001
 }'
```

 - `stashAccountAddress `— delegator account address which keeps tokens.
 - `memo `— arbitrary text data to add to the transactions.
 - `amount `— amount of tokens to unstake in BBN.

Example response: JSON
```
{
 "error": null,
 "result": {
 "amount": 0.0001,
 "currency": "bbn",
 "validatorAddress": "babylonvaloperjj5m7nku1ZlgyUJJ5kH1Rln3bER6eWHAKwKsgC9",
 "stashAccountAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "transactionData": {
 "messages": [
 {
 "typeUrl": "/bbn.staking.v1beta1.MsgUndelegate",
 "value": {
 "stashAccountAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "validatorAddress": "babylonvaloperjj5m7nku1ZlgyUJJ5kH1Rln3bER6eWHAKwKsgC9",
 "amount": {
 "denom": "ubbn",
 "amount": "100"
 }
 }
 }
 ],
 "fee": {
 "amount": [
 {
 "amount": "16384",
 "denom": "ubbn"
 }
 ],
 "gas": "655324"
 },
 "memo": "This is your memo message",
 "encodedBody": "0a9c010a252f636f736d6f732e7374616b696e672e763162657461312e4d7367556e64656c656761746512730a2d636f736d6f733179397765666d6c706d30646a6b74387373656576656b653068747466756b67326136306730721234636f736d6f7376616c6f7065723133326a757a6b3067646d77757876783470687567376d33796d796174786c68393733346734771a0c0a057561746f6d1203313030120b546865206d657373616765",
 "encodedAuthInfo": "0a500a460a1f2f636f736d6f732e63727970746f2e736563703235366b312e5075624b657912230a2103b0c7ac278e1941ac0b65d6bd45d541cae58aa584058fbbd822311b8718708c0e12040a020801180212140a0e0a057561746f6d1205313633383410dcff27"
 },
 "createdAt": "2025-07-25T04:21:51.429Z"
 }
}
```

- `amount `— amount of tokens to stake.
- `currency `— currency of tokens:
 - `atom `— BBN, Babylon Genesis native staking token.
 - `uatom `— 1 BBN = 10⁶ uBBN,
 - `matom `— 1 BBN = 10³ mBBN.

- `validatorAddress `— validator address to which tokens are delegated.
- `stashAccountAddress `— delegator stash account address which keeps tokens.
- `rewardDestinationAddress `— reward destination account address.
- `createdAt `— timestamp of the transaction in the ISO 8601 format.

`transactionData `is the list of data fields to be used to construct the staking transactions:
- `messages `:
 - `typeUrl `— Babylon Genesis network operation type.
 - `delegatorAddress `— delegator address.
 - `validatorAddress `— validator address.
 - `amount `— amount of tokens to unstake.
 - `denom `— currency of tokens.

- `fee `— fee charged for the transaction.
 - `amount `— amount of tokens.
 - `denom `— currency of tokens: `bbn `, `ubbn `, or `mbbn `.
 - `gas `— amount of gas spent for the transaction.

- `memo `— arbitrary text data to add to the transactions.
- `encodedBody `— processable transaction data encoded in the hexadecimal format.
- `encodedAuthInfo `— authorization data, including fee, encoded in the hexadecimal format.

## 2. Sign and send transaction

Use `transactionData `to [sign and send](signing-transaction-baby)the signed transaction to the Babylon Genesis network.

To check the transaction status, send a GET request to [/api/v1/babylon/{network}/transaction/status/{transactionHash}](ref:get-babylon-transaction-status).

Example request (for `babylon-testnet `network): cURL
```
curl --request GET \
 --url https://api.emcd.io/api/v1/babylon/babylon-testnet/transaction/status/EDDA3AE81ACBF56CB1F154F4957779C04F10B6F4C23B13597EFFC61FE05A02D2 \
 --header 'accept: application/json' \
 --header 'authorization: Bearer <token>' \
 --header 'content-type: application/json'
```

- `transactionHash `— hash of the transaction.

Example response: JSON
```
{
 "error": null,
 "result": {
 "status": "success",
 "blockId": 18575267,
 "fee": 0.005952,
 "gas": {
 "used": 202947,
 "wanted": 238047
 },
 "transactionHash": "EDDA3AE81ACBF56CB1F154F4957779C04F10B6F4C23B13597EFFC61FE05A02D2"
 }
}
```

- `status `— transaction status: `success `, `failed `.
- `blockId `— unique identifier of the block in which the transaction has been included.
- `fee `— total fee in BBN charged for processing the transaction.
- `gas `— computational effort required to execute the transaction, measured in gas units.
 - `used `— amount of gas spent for the transaction.
 - `wanted `— maximum gas limit that the transaction initiator was willing to consume for the transaction.

- `transactionHash `— hash of the transaction.

## What's next?

- [Sign and Broadcast Transaction](signing-transaction-baby)
- [Staking API](ref:create-babylon-stake-transaction)reference

