## Stegos Testnet 2 Release Notes

Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure.

This is the second testnet release of the Stegos blockchain. Changes since [TestNet-1](https://github.com/stegos/stegos/releases/tag/v0.1):

- A working implementation of ValueShuffle transaction pooling.
- Blockchain can now be larger than RAM. <sup>[issues](https://github.com/stegos/stegos/issues/545)</sup>.
- Fixed bugs and improved stability of validator group formation. <sup>[issues](https://github.com/stegos/stegos/issues?q=label%3Avrf+milestone%3A%22Sprint+11+-+Testnet+2%22+is%3Aclosed)</sup>
- Improved node bootstrapping. <sup>[issues](https://github.com/stegos/stegos/issues?q=label%3Abootstrap+milestone%3A%22Sprint+11+-+Testnet+2%22+is%3Aclosed)</sup>
- Statically linked binaries that working on any Linux distribution. <sup>[issues](https://github.com/stegos/stegos/issues/508)</sup>
- Added `show escrow` (stake) and `show election` commands to the CLI. <sup>[issues](https://github.com/stegos/stegos/issues?q=label%3Aconsole+milestone%3A%22Sprint+11+-+Testnet+2%22+is%3Aclosed)</sup>
- Added Prometheus monitoring metrics. <sup>[issues](https://github.com/stegos/stegos/issues?q=label%3Amonitoring+milestone%3A%22Sprint+11+-+Testnet+2%22+is%3Aclosed)</sup>
- Decrease stake lock time from 30 days to 15 minutes for easier testing. <sup>[issues](https://github.com/stegos/stegos/issues/547)</sup>
- Minor bug fixes and stability improvements. <sup>[issues](https://github.com/stegos/stegos/milestone/12?closed=1)</sup>

See [the full list of resolved issues on Github](https://github.com/stegos/stegos/milestone/12?closed=1).

Please join us on [Telegram](https://t.me/stegos4privacy) to get test tokens and let us know your thoughts.

### Testnet node installation

#### Linux 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.2/stegos-linux-x64 -o stegos
chmod a+x stegos
./stegos
```

#### macOS 64-bit:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.2/stegos-macos-x64 -o stegos
chmod a+x stegos
./stegos
```

Right after the start the node will print a lot of `INFO` messages with debugging information regarding bootstrapping your node. Press `Enter` to get `stegos>` prompt. To get help enter `help` command at the prompt. 

Please note this release contains breaking changes since [TestNet-1](https://github.com/stegos/stegos/releases/tag/v0.1). Please reset your blockchain database after installing the new binaries:

```
rm -rf database/
```