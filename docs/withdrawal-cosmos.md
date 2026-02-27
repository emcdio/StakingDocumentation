---
title: "Withdrawal"
slug: withdrawal-cosmos
---

# Withdrawal



The withdrawal process in the Cosmos network using the Staking API can be done in a few steps:
- Create an unstaking request.
- Sign and send the transaction to the network.

## 1. Create unstaking request

-

Send a POST request to [/api/v1/cosmos/{network}/staking/unstake](ref:create-cosmos-unstake-transaction).

Example request: cURL
```
curl --request POST \
 --url https://api-test.emcd.io/api/v1/cosmos/cosmoshub-4/staking/unstake \
 --header 'accept: application/json' \
 --header 'authorization: Bearer <token>' \
 --header 'content-type: application/json' \
 --data '
 {
 "delegatorAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "memo": "This is your memo message",
 "amount": 0.0001
 }'
```

 - `stashAccountAddress `— delegator account address which keeps tokens.
 - `memo `— arbitrary text data to add to the transactions.
 - `amount `— amount of tokens to unstake in ATOM.

Example response: JSON
```
{
 "error": null,
 "result": {
 "amount": 0.0001,
 "currency": "atom",
 "validatorAddress": "cosmosvaloper132juzk0gdmwuxvx4phug7m3ymyatxlh9734g4w",
 "delegatorAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "transactionData": {
 "messages": [
 {
 "typeUrl": "/cosmos.staking.v1beta1.MsgUndelegate",
 "value": {
 "delegatorAddress": "cosmos1y9wefmlpm0djkt8sseeveke0httfukg2a60g0r",
 "validatorAddress": "cosmosvaloper132juzk0gdmwuxvx4phug7m3ymyatxlh9734g4w",
 "amount": {
 "denom": "uatom",
 "amount": "100"
 }
 }
 }
 ],
 "fee": {
 "amount": [
 {
 "amount": "16384",
 "denom": "uatom"
 }
 ],
 "gas": "655324"
 },
 "memo": "This is your memo message",
 "encodedBody": "0a9c010a252f636f736d6f732e7374616b696e672e763162657461312e4d7367556e64656c656761746512730a2d636f736d6f733179397765666d6c706d30646a6b74387373656576656b653068747466756b67326136306730721234636f736d6f7376616c6f7065723133326a757a6b3067646d77757876783470687567376d33796d796174786c68393733346734771a0c0a057561746f6d1203313030120b546865206d657373616765",
 "encodedAuthInfo": "0a500a460a1f2f636f736d6f732e63727970746f2e736563703235366b312e5075624b657912230a2103b0c7ac278e1941ac0b65d6bd45d541cae58aa584058fbbd822311b8718708c0e12040a020801180212140a0e0a057561746f6d1205313633383410dcff27"
 },
 "createdAt": "2023-11-03T10:10:05.407Z"
 }
}
```

- `amount `— amount of tokens to stake.
- `currency `— currency of tokens:
 - `atom `— ATOM, Cosmos native staking token.
 - `uatom `— 1 ATOM = 10⁶ uATOM,
 - `matom `— 1 ATOM = 10³ mATOM.

- `validatorAddress `— validator address to which tokens are delegated.
- `stashAccountAddress `— delegator stash account address which keeps tokens.
- `rewardDestinationAddress `— reward destination account address.
- `createdAt `— timestamp of the transaction in the ISO 8601 format.

`transactionData `is the list of data fields to be used to construct the staking transactions:
- `messages `:
 - `typeUrl `— Cosmos network operation type.
 - `delegatorAddress `— delegator address.
 - `validatorAddress `— validator address.
 - `amount `— amount of tokens to unstake.
 - `denom `— currency of tokens.

- `fee `— fee charged for the transaction.
 - `amount `— amount of tokens.
 - `denom `— currency of tokens: `atom `, `uatom `, or `matom `.
 - `gas `— amount of gas spent for the transaction.

- `memo `— arbitrary text data to add to the transactions.
- `encodedBody `— processable transaction data encoded in the hexadecimal format.
- `encodedAuthInfo `— authorization data, including fee, encoded in the hexadecimal format.

## 2. Sign and Send Transaction

Use `transactionData `to [sign and send](signing-transaction-cosmos)the signed transaction to the Cosmos network.

To check the transaction status, send a GET request to [/api/v1/cosmos/{network}/transaction/status/{transactionHash}](ref:get-cosmos-transaction-status).

Example request: cURL
```
curl --request GET \
 --url https://api-test.emcd.io/api/v1/cosmos/cosmoshub-4/transaction/status/ADD7B2791E1959075D1836D4BCC71ED256CCD724459F9BD8862D85E205075D47 \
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
 "transactionHash": "ADD7B2791E1959075D1836D4BCC71ED256CCD724459F9BD8862D85E205075D47"
 }
}
```

- `status `— transaction status: `success `, `failed `.
- `blockId `— unique identifier of the block in which the transaction has been included.
- `fee `— total fee in ATOM charged for processing the transaction.
- `gas `— computational effort required to execute the transaction, measured in gas units.
 - `used `— amount of gas spent for the transaction.
 - `wanted `— maximum gas limit that the transaction initiator was willing to consume for the transaction.

- `transactionHash `— hash of the transaction.

## What's next?

- [Staking API](ref:cosmos)reference

