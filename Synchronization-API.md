This API is for a ØMQ client to keep its accounting of transactions in sync against an instance of Haskoin Wallet.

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
  "request": "ad15ea5e"
}
```

If the client has not synchronized before, the block hash should be null. This will trigger a full synchronization.

The server will reply with a JSON object containing a list of blocks and transaction hashes that will build on the client chain. If the client’s best block is no longer on the main chain, the server will attempt to locate the pivot point and send all blocks from that one. Else the server will just send the latest 2000 blocks hoping for the client to find one anchored to its version of the chain.

#### Synchronization Response

```json
{
  "result": [
    {
      "block": "fee1dead",
      "height": 634508,
      "previous": "ad15ea5e",
      "txs": [
        "deadbeef"
      ]
    }
  ]
}
```

If the client should receive more than 2,000 blocks, the response will be truncated to contain only 2,000 blocks. When the client receives 2,000 entries in the synchronization response, it should send another synchronization request to get the remaining blocks until it receives a synchronization response that contains less than 2,000 entries.

An empty list in the synchronization response means that the client is already at the best block as known by the server.

When synchronizing, a client must keep all its mappings up-to-date.

When a client does not know about a transaction, it should request it via a general transaction request.

#### Transaction Request

```json
{
  "method": "getfulltransaction",
  "request": "deadbeef"
}
```

#### Transaction Response

```json
{
  "result": {
    "txid": "deadbeef",
    "status": "building",
    "confirmations": 1,
    "nosighash": "baddcafe",
    "fee": 10000,
    "accounts": {
      "account1": 344820000,
      "account2": -344830000
    },
    "inputs": [
      {
        "address": "1account2Address",
        "amount": 350330000
      }
    ],
    "outputs": [
      {
        "address": "1account1Address",
        "amount": 344820000
      },
      {
        "address": "1account2Change",
        "amount": 5500000
      },
      {
        "address": null,
        "amount": 0
      }
    ]
  }
}
```

Transaction status can be "building", "pending" or "dead".

A client may want to request all unconfirmed transactions after done synchronizing:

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
    "deadbeef",
    "1337d00d"
  ]
}
```

Get any unknown transaction using the transaction request message.

If there are transactions that have neither confirmed nor show up in the mempool synchronization, they may be dead. Request them to check if their status is such and remove them from the mappings if that is the case. If a confirmed transaction shares a no-signature transaction hash with an unconfirmed transaction, the unconfirmed one is dead.
