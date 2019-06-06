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
* <a href="#node_notifications">Node Notifications</a>
  - <a href="#sync_changed">SyncChanged</a>
  - <a href="#epoch_changed">EpochChanged</a>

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

## <a name="wallet_notifications"></a> Wallet Notifications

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

## <a name="node_notifications">Node Notifications

## <a name="sync_changed"></a>Synchronization Status Changed

```
{
  "notification": "sync_changed",
  "is_synchronized": false,
  "epoch": 1,
  "offset": 3,
  "view_change": 0,
  "last_block_hash": "556610b75508de06fbede1d93c9f34428f284ea73016be263b8bc7429bcbb8b7",
  "last_macro_block_hash": "2e664915cf3145c64581e8389e536c4901b4945474e86cc354fe07bae768af42",
  "last_macro_block_timestamp": {
    "secs_since_epoch": 1559304077,
    "nanos_since_epoch": 243000000
  },
  "local_timestamp": {
    "secs_since_epoch": 1559821128,
    "nanos_since_epoch": 566407847
  }
}
```

## <a name="epoch_changed"></a>Epoch Changed

```
{
  "notification": "epoch_changed",
  "epoch": 1,
  "facilitator": "5e15e449ba6477d3156756c9f7bed90c19ace6c6402fee42d79071de1a40087b016f3a69000ab2123301da3215b00b9807e0ab055f6365bb2c1acf4adf00eeed00",
  "validators": [
    [
      "07f6e7ce438aae21464ea0eb186b9b7432646c58e3c7aa236ad431503bbffd42dcece56f184c19c124da148e8d90e5e3132a0f0c324019ee4dab6b9111a658f800",
      62
    ],
    [
      "0a6d3676c60c57ad1e46bdfe669a0742f931f6b283b7809dd3b4ab7e371ddbd23e5dc3977d7fe25b4dbe6ba89a22cbfb6c7209a3a39de3f2434bc0095f7a8f5f00",
      61
    ],
    [
      "184f405517ffbec73b4face04912d685ecde28f6ba8f0984c66dd8488cbba37a99b900ef0783750ba4df07a113a8a29efd16c10611e9239c0402339cd92e1ce501",
      62
    ],
    [
      "241ada236c3d9d492fe761be6e8f44dea169892a709480095580aab579b91b7a8d51f220c67c4ac5ae9f9fcbb695f4b31e2db9af7a1c77d01685bdfd5ca601bb01",
      67
    ],
    [
      "2df3a611ed0bd83c198bbbc6b0de443f63083686087c3b3b56a542e32d23fbfb73cfa718647c23f38ac6ddb70380cd7c0665f5eab4e14313cb5e99fa376d37eb00",
      62
    ],
    [
      "408f41bb134d5e9b29f26d518476daad2ebc29c87c650efdafec096466987378a2ce9ee647a1a49cd3ec23d0e8bc7a809de662b4e17ceb62c6137ddf376fed8f01",
      65
    ],
    [
      "417c07d0c7e8ea3d6e31668231a723d96755b67c227b03a4147b684a8c2c3c96aad8a5c53dca204ad3dcda7cbe7a57141e2c6a4629b646af77f3d6f7ec358fa800",
      67
    ],
    [
      "5a613d0c5986b9382f9e8a82a21b43cc87745b8b83f759fc8e6d7e315602eda3de60a3dd903b310a6848263af9c62e0ec12eb458a10779a5ac733aea1877510800",
      55
    ],
    [
      "5e15e449ba6477d3156756c9f7bed90c19ace6c6402fee42d79071de1a40087b016f3a69000ab2123301da3215b00b9807e0ab055f6365bb2c1acf4adf00eeed00",
      63
    ],
    [
      "750e9d7a88bc4569a6cea52f2e319a46ea2f2e35c6aa486ce4f16aa870a8e06219ce05876f71b4e63f6870fc06a54189b6015f434c0af8666c5e6f7f79006d1700",
      71
    ],
    [
      "9e69d781072d351789c0ecec09965404700d0bef7a1f1f3c66815c0f54710c2e23e31fc0b6cafbf4108eb3fc1ed0cdceea15e38d7401b1c2c1d963059ad06b4000",
      72
    ],
    [
      "a70cb58e99ca4b5d2698328e16cc959dc112741c964048c4de24b108fbe40b955b2a0adf511e1cab4405f8510888d523c32f21c92b36c5435f07b08a47a0bb8700",
      52
    ],
    [
      "af65760b517c3d2ec5186562e2cb6cab6c71ae7253847fffe35080d0fb2ed8226115d5bc284b9116bf5622032e41f53d6dc4935f87023754c183625e5f5bfa3801",
      66
    ],
    [
      "ca1ee5bd62ef54d57e805182d501da8c1769dbfaea08a02d0816025de1fc7b27a65aca6da58595369cd1259c69a38dd39cbf175c563f3bb86322093266ea6cea01",
      62
    ],
    [
      "d2c52435fb6c11617c89113f44a5905fa47b6f2a6e5f1b94b7f6c5e74f1d0f1c0a60b651bd1e3bc30d6a0f087b205e4ade65858c1072f219c7759300d742f1fa01",
      54
    ],
    [
      "f015b59dac6c89f60c80bf61c5ed55a92b1ab68eb0c9affc9db3ca609f4b8bbdccff7c55ca9efaaf7b6e535587ed558b7c2162289c3f48943d51b6f65b5c062a01",
      59
    ]
  ]
}
```


