## Stegos Testnet 1 Release Notes

Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure.

This is the first testnet release of the Stegos blockchain and it contains the following features:

 - Basic CLI-based wallet
 - Node bootstrap and sync
 - Basic transactions with cloaked pubkeys and amounts using Pedersen Commitments and Bulletproofs
 - Staking and un-staking for validators
 - Blockchain data persistence
 - P2P gossip implementation using libp2p, with multicast based on floodsub and unicast based on Kademlia routing
 - Block verification and co-signing by validators using Collective Signing with BLS-signatures
 - pBFT-based consensus protocol
 - Fixed validator committee consisting of all nodes with stakes >= 1000 STG
 - Initial randomness generation using VRF-based ticket broadcast and cryptographic sortition

Please join us on [Telegram](https://t.me/stegos4privacy) to get test tokens and let us know your thoughts.

### Testnet node installation

#### Linux 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.1/stegos-linux-x64 -o stegos
chmod a+x stegos
./stegos
```

#### macOS 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.1/stegos-macos-x64 -o stegos
chmod a+x stegos
./stegos
```

Right after the start the node will print a lot of `INFO` messages with debugging information regarding bootstrapping your node. Press `Enter` to get `stegos>` prompt. To get help enter `help` command at the prompt. To get support or collect testnet tokens, feel free to join our group on Telegram: https://t.me/stegos4privacy. 