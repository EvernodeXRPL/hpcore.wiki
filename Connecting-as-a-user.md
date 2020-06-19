Hot Pocket is a smart contract hosting platform. As a user of such smart contracts you can interact with them via Hot Pocket. Hot Pocket uses web sockets for user connections so you can use any language which supports web sockets to create a client application which can connect to Hot Pocket on behalf of a user.

[Example Hot Pocket client (NodeJs)](https://github.com/HotPocketDev/core/tree/master/examples/hpclient)

### Connecting to Hot Pocket
In order to initiate a web socket connection to Hot Pocket, you need to find out the host IP address and the port of the Hot Pocket node you wish to connect to (eg. wss://localhost:8080). On the Hot Pocket side, the listening port for user connections is specified on `pubport` configuration. To connect with Hot Pocket, all your client application needs to do is establish a TLS web socket connection to the correct host and port.

### Public user challenge
Upon initiating a user connection, Hot Pocket will issue your client a JSON challenge message which you need to sign and reply with JSON message format. The client application need to generate a signing key pair and use this for Hot Pocket challenge signing.

This is an example of a public user challenge issued by Hot Pocket.

**Challenge message**
```
{
  "version": "<protocol version>",
  "type": "public_challenge",
  "challenge": "<hex encoded challenge string>"
}
```

When the client receives the challenge, it needs to respond by signing the challenge using its private key, and then reply with a message containing its public key and the challenge signature. Here's an example of a valid response:

**Challenge response**
```
{
   "type": "challenge_resp",
   "challenge": "<original hex encoded challenge>",
   "sig": "<hex encoded signature of the challenge>",
   "pubkey": "<hex encoded public key of the user>" (prefixed with 'ed')
}
```

**Note: Hex encoded public key must have "ed" appended as the prefix.**

If the challenge response is valid and the signature is verified, Hot Pocket will switch the user connection into binary mode bridging a I/O channel between the user client application and the smart contract. If for some reason the challenge response is invalid, Hot Pocket will immediately drop the web socket connection.

### Contract input/output
Any input that must be passed onto the contract must be signed by the user's private key and enclosed in a predefined container format which is depicted below:

#### Contract input container
```
{
   "type": "contract_input",
   "sig": "<hex encoded signature of the content>",
   "content": "<stringified json input container message>"
}
```
Format of the stringified json input container message which should reside in the `content` field must be as follows:
```
{
   "nonce": "<random string with optional sorted order>",
   "input": "<hex encoded contract input content>",
   "max_ledger_seqno": <integer> (Specifies the maximum ledger sequence no. that this input is valid for)
}
```
* `nonce` : Can be used to specify the order of which Hot Pocket should process your inputs.
* `input` : This is the actual input that must be passed on to the smart contract.
* `max_ledger_seqno` : Hot Pocket will discard the message if it couldn't process the input before it reached max_ledger_seqno. You can retrieve the current ledger sequence no. using the [[stat]](https://github.com/HotPocketDev/core/wiki/Connecting-as-a-user#hot-pocket-status) message mentioned below.

##### Input request result
Hot Pocket will respond every input with a result message that indicate whether the input was accepted or rejected for processing. Format of the request result is as follows:
```
{
   "type": "request_status_result",
   "status": "<accepted|rejected>",
   "reason": "<reason code>",
   "origin": {
       "type": "contract_input",
       "sig": "<original message signature in hex>"
   }
}
```
- Status:`accepted` - The contract input was accepted for eventual submission to consensus processing.
- Status:`rejected` - The contract input was rejected due to the reason mentioned in `reason` field.
- Possible values in `reason` field - `bad_msg_format`, `invalid_msg_type`, `dup_msg`, `bad_sig`, `appbill_balance_exceeded`, `max_ledger_expired`

#### Contract output container

Contract output is returned in the following message format.
```
{
   "type": "contract_output",
   "lcl": "<last closed ledger id>",
   "lcl_seqno": <integer>, (Sequence no. of the lcl)
   "content": "<hex encoded contract output>"
}
```

### Read requests
The user can send requests to the contract that does not have to be circulated in consensus. This can be used to get fast responses to read-only requests that are GUARANTEED to not to modify contract state.

#### Read request container

```
{
   "type": "contract_read_request",
   "content": "<hex encoded content>"
}
```

#### Read request response

```
{
   "type": "contract_read_response",
   "content": "<hex encoded contract output>"
}
```

### Hot Pocket Status

**Status request**
```
{
   "type": "stat"
}
```

**Status response**
```
{
   "type": "stat_resp",
   "lcl": "<last closed ledger id>",
   "lcl_seqno": <integer>, (Sequence no. of the lcl)
}
```