---
title: "Withdrawal"
slug: withdrawal-osmosis
---

# Withdrawal



The withdrawal process in the Osmosis network using the Staking API can be done in a few steps:
- Create an unstaking request.
- Sign and send the transaction to the network.

## 1. Create unstaking request

-

Send a POST request to [/api/v2/osmosis/{network}/stakes/actions/undelegate](ref:create-osmosis-unstake-transaction).

Example request (for `osmo-test-5 `network): cURL
```
curl --request POST \
 --url https://api-test.emcd.io/api/v2/osmosis/osmo-test-5/stakes/actions/undelegate \
 --header 'accept: application/json' \
 --header 'authorization: Bearer <token>' \
 --header 'content-type: application/json' \
 --data '
 {
 	 "stashAccountAddress": "osmo1f3duxu3trtpmlkqkvth7774vwpanmwqn0fldr7",
 	 "memo": "This is your memo message",
 	 "amount": 0.1
		 }'
```

 - `stashAccountAddress `— delegator account address which keeps tokens.
 - `memo `— arbitrary text data to add to the transactions.
 - `amount `— amount of tokens to unstake in OSMO.

Example response: JSON
```
{
 "error": null,
 "result": {
 "amount": 0.1,
 "currency": "osmo",
 "validatorAddress": "osmovaloper1cyt930yx0xcmpy68k260cdlrt8g6v43d4at270",
 "stashAccountAddress": "osmo1f3duxu3trtpmlkqkvth7774vwpanmwqn0fldr7",
 "rewardDestinationAddress": "osmo1f3duxu3trtpmlkqkvth7774vwpanmwqn0fldr7",
 "transactionData": {
 "messages": [
 {
 "typeUrl": "/cosmos.staking.v1beta1.MsgUndelegate",
 "value": {
 "delegatorAddress": "osmo1f3duxu3trtpmlkqkvth7774vwpanmwqn0fldr7",
 "validatorAddress": "osmovaloper1cyt930yx0xcmpy68k260cdlrt8g6v43d4at270",
 "amount": {
 "denom": "uosmo",
 "amount": "100000"
 }
 }
 }
 ],
 "fee": {
 "amount": [
 {
 "amount": "19065",
 "denom": "uosmo"
 }
 ],
 "gas": "381300"
 },
 "memo": "This is your memo message",
 "encodedBody": "0a9b010a252f636f736d6f732e7374616b696e672e763162657461312e4d7367556e64656c656761746512720a2b6f736d6f3166336475787533747274706d6c6b716b76746837373734767770616e6d77716e30666c64723712326f736d6f76616c6f7065723163797439333079783078636d707936386b32363063646c7274386736763433643461743237301a0f0a05756f736d6f120631303030303012195468697320697320796f7572206d656d6f206d657373616765",
 "encodedAuthInfo": "0a500a460a1f2f636f736d6f732e63727970746f2e736563703235366b312e5075624b657912230a2103a3f4504804072284290dfa67038a17cbfd63c8da8dd51100b4adc4c1884ba3c112040a020801180b12140a0e0a05756f736d6f1205313930363510f4a217",
 "messageHash": "b60772343727708d9ca97bcde00046644028e9cf57e4f06030b8f2ad74eceb29"
 },
 "createdAt": "2025-11-27T21:30:10.463Z"
 }
}
```

- `amount `— amount of tokens to stake.
- `currency `— currency of tokens:
 - `atom `— OSMO, Osmosis native staking token.
 - `uosmo `— 1 OSMO = 10⁶ uOSMO,
 - `mosmo `— 1 OSMO = 10³ mOSMO.

- `validatorAddress `— validator address to which tokens are delegated.
- `stashAccountAddress `— delegator stash account address which keeps tokens.
- `rewardDestinationAddress `— reward destination account address.
- `createdAt `— timestamp of the transaction in the ISO 8601 format.

`transactionData `is the list of data fields to be used to construct the staking transactions:
- `messages `:
 - `typeUrl `— Cosmos SDK operation type.
 - `delegatorAddress `— delegator address.
 - `validatorAddress `— validator address.
 - `amount `— amount of tokens to unstake.
 - `denom `— currency of tokens.

- `fee `— fee charged for the transaction.
 - `amount `— amount of tokens.
 - `denom `— currency of tokens: `osmo `, `uosmo `, or `mosmo `.
 - `gas `— amount of gas spent for the transaction.

- `memo `— arbitrary text data to add to the transactions.
- `encodedBody `— processable transaction data encoded in the hexadecimal format.
- `encodedAuthInfo `— authorization data, including fee, encoded in the hexadecimal format.
- `messageHash `— unique identifier of the message in the Inter-Blockchain Communication (IBC) protocol used by Osmosis.

## 2. Sign and send transaction

Use `transactionData `to [sign and send](signing-transaction-osmosis)the signed transaction to the Osmosis network.

To check the transaction status, send a GET request to [/api/v2/osmosis/{network}/transactions/{transactionHash}/status](ref:get-osmosis-transaction-status).

Example request (for `osmo-test-5 `network): cURL
```
curl --request GET \
 --url https://api-test.emcd.io/api/v2/osmosis/osmo-test-5/transactions/DFE7393696A402AC7DD67FCD3BB3EDB99E6EC414F4B879A80D234DFB1A6EECBD/status \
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
 "blockId": 41826999,
 "fee": 0.024968999999999998,
 "gas": {
 "used": 336964,
 "wanted": 499373
 },
 "transactionHash": "DFE7393696A402AC7DD67FCD3BB3EDB99E6EC414F4B879A80D234DFB1A6EECBD"
 }
}
```

- `status `— transaction status: `success `, `failed `.
- `blockId `— unique identifier of the block in which the transaction has been included.
- `fee `— total fee in OSMO charged for processing the transaction.
- `gas `— computational effort required to execute the transaction, measured in gas units.
 - `used `— amount of gas spent for the transaction.
 - `wanted `— maximum gas limit that the transaction initiator was willing to consume for the transaction.

- `transactionHash `— hash of the transaction.

## What's next?

- [Staking API](ref:osmosis)reference

