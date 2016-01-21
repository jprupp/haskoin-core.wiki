This document describes the synchronization API as it will be supported by Haskoin in the near future.

# Synchronizing Transactions with Haskoin Server

This document specifies how a ØMQ client can keep its own database of transactions up-to-date with respect to an instance of Haskoin Server.

## Use Case

A client of Haskoin Wallet wants to keep wallet transactions updated. The client needs to know about new transactions and blocks that confirm (or unconfirm) existing transactions.

## Implementation

### Data Structures Kept By Client

The client must keep these mappings as a minimum:

* Map of accounts to no-signature transaction hashes and amounts
* Bidirectional map of no-signature transaction hashes to transaction ids
* Map of transaction ids to block hashes
* Bidirectional map of block hashes to block heights (only main chain)

Optionally, the client may want to keep information on blockchain forks as it encounters them, or a list of transactions deemed dead.

### Synchronization Process

Client sends a synchronization request including its best block hash (TODO: correct encoding):

#### Synchronization Request

```json
{
  "method": "synchronize",
  "request": "0000000000227f198922355984fb96df8b6a462bbd6c1f59dac5be2ffcd80aba"
}
```

If the client has not synchronized before, the block hash should be null. This will trigger a full synchronization.

The server will reply with a JSON object containing a list of blocks and transaction hashes that will build on the client chain. If the client’s best block is no longer on the main chain, the server will attempt to locate the
pivot point and send all blocks from that one. Else the server will just send the latest 2000 blocks hoping for the client to find one anchored to its version of the chain.

#### Synchronization Response

```json
{
  "result": [
    {
      "block": "0000000000227f198922355984fb96df8b6a462bbd6c1f59dac5be2ffcd80aba",
      "height": 634508,
      "previous": "000000000006b54815af9ac3665477db7f9e098485c4050ce75065e9c5b00f08",
      "txs": [
        "a6eaf7e2b78abe4c1c3e2c7c22316bee78791abd71328256d8443e5366f160a9"
      ]
    }
  ]
}
```

If the client should receive more than 2,000 blocks, the response will be truncated to contain only 2,000 blocks. When the client receives 2,000 entries in the synchronization response, it should send another synchronization request
to get the remaining blocks until it receives a synchronization response that contains less than 2,000 entries.

An empty list in the synchronization response means that the client is already at the best block as known by the server.

When synchronizing, a client must keep all its mappings up-to-date.

When a client does not know about a transaction, it should request it via a general transaction request.

#### Transaction Request

```json
{
  "method": "getfulltransaction",
  "request": "a6eaf7e2b78abe4c1c3e2c7c22316bee78791abd71328256d8443e5366f160a9"
}
```

#### Transaction Response

```json
{
  "result": {
    "txid": "a6eaf7e2b78abe4c1c3e2c7c22316bee78791abd71328256d8443e5366f160a9",
    "status": "building",
    "confirmations": 1,
    "nosighash": "1f79544c687230db3545c7346db14685cdff59298decdbb3abb6e50577dc4ddb",
    "amounts": {
      "account1": 593750000,
      "account2": 31250000
    }
  }
}
```

Transaction status can be "building", "pending" or "dead".

A client may want to request all unconfirmed transactions after done:

#### Mempool Synchronization Request

```json
{
  "method": "getmempool",
  "request": null
}
```

#### Mempool Synchronization Response

```json
{
  "result": [
    "608a8e632a3daf3335cbb49550a19fc6c02033d50f079128c0cdc97de8cc273d",
    "e72862665af1a221f10d2d0a419c764e7bf870dd6dea87ceee0a6eb57bef3d7d"
  ]
}
```

Get any unknown transaction using the transaction request message.

If there are transactions that have neither confirmed nor show up in the mempool synchronization, they may be dead. Request them to check if their status is such and remove them from the mappings if that is the case. If a confirmed
transaction shares a no-signature transaction hash with an unconfirmed transaction, the unconfirmed one is dead.
