## Stegos Mainnet Alpha 1 Release Notes

Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure.

This is a preview release of upcoming Mainnet of Stegos Platform. This alpha version is considered mostly feature-complete. All core features have been implemented, yet some improvements and bug fixes need to be made for the final release.

### New in Stegos v0.8:

- Created an innovative blockchain compression technology to remove intermediate intra-epoch blocks after reaching the final pBFT consensus in validator group. Together with blockchain pruning technology this makes Stegos the most compact blockchain ever.
- Added Service Awards, a new incentive for validators to stay online. Each blocks contributes 1/3 of mined rewards into a special fund, which is periodically transferred to an arbitrary active validator.
- Reached 10x performance boost on Bulletproof validation. A single Bulletproof verification is now just 10 ms.
- Increased performance of node synchronization and disk recovery from 200 to 6000 epochs per hour. We keep working on optimizing underlying crypto primitives.
- Fine-tuned blockchain constants to get a trade off between finality time and node synchronization time. 
- HashCash: more bug-fixing, Network, bug fixing of HashCash protocol.
- Fork Resolution: more bug-fixing, Consensus, bug fixing of fork resolution mechanism for micro blocks
- UTXO Timestamp Locking, Core Blockchain, implement locking of UTXOs
- PublicPaymentUTXO: additional tx validation rules, Core Blockchain, implement additional transaction verification rules for transactions involving public payment UTXOs
- PublicPaymentUTXO: support in wallet, Wallet, implement support for public payment UTXOs usage in wallet

See previous [releases](https://github.com/stegos/stegos/releases) and [the project plan](https://github.com/stegos/stegos/wiki/project-plan#sprint16) for additional information.

### Installation

If you upgrading from the previous release, please reset your blockchain database first:

```
rm -rf database/
```

#### Linux 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.8/stegos-linux-x64 -o stegos
chmod a+x stegos
./stegos
```

#### macOS 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.8/stegos-macos-x64 -o stegos
chmod a+x stegos
./stegos
```

Right after the start the node will print a lot of `INFO` messages with debugging information regarding bootstrapping your node. Press `Enter` to get `stegos>` prompt. To get help enter `help` command at the prompt. 

### Feedback

Please join us on [Telegram Chat](https://t.me/stegos4privacy) to get test tokens and let us know your thoughts.
Subscribe to official [Telegram Channel](https://t.me/stegos4privacy_official) for the latest news.