# WebSocket API

* <a href="#wallet_rpc">Wallet RPC</a>
  - <a href="#balance_info">Balance Information</a>
  - <a href="#keys_info">Keys Information</a>
  - <a href="#utxo_info">UTXO Information</a>
  - <a href="#payment">Payment</a>
  - <a href="#secure_payment">ValueShuffle Payment</a>
  - <a href="#stake">Staking</a>
  - <a href="#unstake">Unstaking</a>
* <a href="#wallet_notifications">Wallet Notifications</a>
  - <a href="#balance_changed">Balance Changed</a>
  - <a href="#payment_received">Payment Received</a>
* <a href="#node_rpc">Node RPC</a>
  - <a href="#escrow_info">Information about stakes</a>
  - <a href="#election_info">Election Info</a>

## <a name="wallet_rpc"> Wallet RPC

Wallet RPC is a synchronous interface.

Any request can return an error:

```
{
  "response": "error",
  "error": "Not enough money."
}
```

All requests supports an opaque `id` field which can be used to match responses with requests:

```
{"request": "balance_info"}
{"response":"balance_info","balance":999996000}

{"request": "balance_info", "id": 2}
{"response":"balance_info","balance":999996000,"id":2}
```

### <a name="balance_info"></a> Balance Information

Returns information about current wallet's balance.

**Request:**

```
{"request": "balance_info"}
```

**Response:**

```
{
  "response": "balance_info",
  "balance": 999996240
}
```

## <a name="keys_info"></a> Keys Information

Returns information about wallet's keys.

**Request:**

```
{
  "request": "keys_info"
}
```

**Response:**

```
{
  "response": "keys_info",
  "wallet_pkey": "84a7e8b14b66b4567fce12b5589a93f2f6ed4404e86f3adb148ca981fb6c7a54",
  "network_pkey": "19203134de68089864d5a5c421f340d02a0f68816c3204836d4fbd019a4dac62d4311ca4f947e4f1603f43f5fa861d6f3c948c95ab0956e222b12294a97caca600"
}
```

## <a name="unspent_info"></a> UTXO Info

Returns information about wallet's UTXO.

**Request:**

```
{
  "request": "unspent_info"
}
```

**Response:**

```
{
  "response": "unspent_info",
  "unspent": [
    [
      "37f2b8f9f4651f4e6def5aa08d2121c067104fd8959525ae507feaba06b67b7a",
      60
    ],
    [
      "2abf93f16f9dc16cdbbe13eea2a9d73be880ace186724835d93a9ec71244ebc5",
      60
    ],
    [
      "2e884b492d5a7ef18d06b258a294f9565abc7400d29bc81fd961494e2b904253",
      60
    ],
    [
      "fd5bf2924e441a8fabc016300c1204094db6717ed64dc69026326859bc6377e7",
      60
    ],
    [
      "a381a5cb77d3726ee39850e38c32a28189f1e6dd7bedcd34e12c34defdf619fd",
      60
    ],
    [
      "96bd73673340e323b3fb05b7634d0ac278394bfd488b5946bb636d6ed8c0e8fa",
      999996000
    ],
    [
      "0175bb8600cceb9e037ae6605ebbc26f8659354604a8b353a4ebae1dd190d2a5",
      60
    ]
  ],
  "unspent_stakes": [
    [
      "1da1e6eca013e67b69e7f4b5a56ecd4e984cf7524667a71961297a8d9fd84d65",
      1000
    ]
  ]
}
```

## <a name="payment"></a>Payment

Creates a new transaction to transfer money.

**Request:**

```
{
  "request": "payment",
  "recipient": "84a7e8b14b66b4567fce12b5589a93f2f6ed4404e86f3adb148ca981fb6c7a54",
  "amount": 100,
  "comment": "hello"
}
```

**Response:**

```
{
  "response": "transaction_created",
  "tx_hash": "227d02f58d6ce980ac3e81bd9bda02cce208747b14f68c38f8330987832bb2fd",
  "fee": 2
}
```

## <a name="secure_payment"></a>ValueShuffle Payment

Starts ValueShuffle.

**Request:**

```
{
  "request": "secure_payment",
  "recipient": "84a7e8b14b66b4567fce12b5589a93f2f6ed4404e86f3adb148ca981fb6c7a54",
  "amount": 100,
  "comment": "hello"
}
```

**Response:**

```
{
  "response": "value_shuffle_started",
}
```

## <a name="stake"></a>Staking

**Request:**

```
{
  "request": "stake",
  "amount": 100
}
```

**Response:**

```
{
  "response": "transaction_created",
  "tx_hash": "1861a260444fa39bbdb2b9cbd1bd440a02fa225345afd4aff7c6f0096d6986ea",
  "fee": 2
}
```

## <a name="unstake"></a>Unstaking

**Request:**

```
{
  "request": "unstake",
  "amount": 100
}
```

**Response:**

```
{
  "response": "transaction_created",
  "tx_hash": "17dd4282857072b2ef91b61b797d9da3b6f8d36d8d6628ec3822ff6e1c4def87",
  "fee": 2
}
```

**Request:**

```
{
  "request": "unstake_all",
}
```

**Response:**

```
{
  "response": "transaction_created",
  "tx_hash": "17dd4282857072b2ef91b61b797d9da3b6f8d36d8d6628ec3822ff6e1c4def87",
  "fee": 2
}
```

## Notifications

Out of band notifications.

## <a name="balance_changed"></a>Balance Changed

```
{
  "notification": "balance_changed",
  "balance": 999996010
}
```


## <a name="payment_received"></a>Payment Received

```
{
  "notification": "payment_received",
  "amount": 10,
  "comment": ""
}
```

## <a name="node_rpc"> Node RPC

### <a name="escrow_info"></a> Information about stakes

**Request:**

```
{
  "request": "escrow_info"
}
```

**Response:**

```
{
  "response": "escrow_info",
  "validators": [
    {
      "network_pkey": "28a7af688baca1132a5a5b9783b550d7407f411842f04d339338b1dca32bfa54a8d761562a29a3b84ce7274631f13c97d9e906180339d39807fe86058c5f77d901",
      "total": 1000,
      "stakes": [
        {
          "output_hash": "04310e00404583a42fc8a87de3c6af95539072462050f5ab490e49685847bbab",
          "bonding_timestamp": 1554389106145,
          "amount": 1000
        }
      ]
    },
    {
      "network_pkey": "6184153c3744d3d093afbf3170bcb130d1f2eaeedc3f608cf95c3d799c9cb761aa507b7cc27e4299b856ea04b993dabc92e02bc3ee2f833dc271fea9d1364f0f01",
      "total": 1000,
      "stakes": [
        {
          "output_hash": "2cb133d0ba769eae0a67ee4266ef17aaeacd80b68ce8234e532841760fbf4aca",
          "bonding_timestamp": 1554389106145,
          "amount": 1000
        }
      ]
    },
    {
      "network_pkey": "d72b0d2a1d94f2a454bb59fe651d94732870ec9790b3e67c161c317d6c84d520b0c5dc9897cfc91409f272d4c6a929b5ae736bcf7de89843e51440c8359c550d01",
      "total": 1000,
      "stakes": [
        {
          "output_hash": "74574f1d092b3172d90a3f6f40c9828a202a69c274a66bb5ba42d234b45dd0f1",
          "bonding_timestamp": 1554389106145,
          "amount": 1000
        }
      ]
    },
    {
      "network_pkey": "19203134de68089864d5a5c421f340d02a0f68816c3204836d4fbd019a4dac62d4311ca4f947e4f1603f43f5fa861d6f3c948c95ab0956e222b12294a97caca600",
      "total": 1000,
      "stakes": [
        {
          "output_hash": "1da1e6eca013e67b69e7f4b5a56ecd4e984cf7524667a71961297a8d9fd84d65",
          "bonding_timestamp": 1554389106145,
          "amount": 1000
        }
      ]
    }
  ]
}
```

### <a name="election_info"></a> Election Status

**Request:**

```
{
  "request": "election_info"
}
```

**Response:**

```
{
  "response": "election_info",
  "height": 2,
  "view_change": 0,
  "slots_count": 1000,
  "last_leader": null,
  "current_leader": "6184153c3744d3d093afbf3170bcb130d1f2eaeedc3f608cf95c3d799c9cb761aa507b7cc27e4299b856ea04b993dabc92e02bc3ee2f833dc271fea9d1364f0f01",
  "next_leader": "d72b0d2a1d94f2a454bb59fe651d94732870ec9790b3e67c161c317d6c84d520b0c5dc9897cfc91409f272d4c6a929b5ae736bcf7de89843e51440c8359c550d01"
}
```