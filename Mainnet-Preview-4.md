Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure.

This is a bug fix release, containing more than 100 fixes since [Mainnet Preview 3](https://github.com/stegos/stegos/releases/tag/v0.10).

### Changes in Stegos v0.11:

- Improved overall stability and performance of Snowball mixing protocol, now works stable and predictable on even on unreliable 3G/4G mobile data connections. **[Snowball]**
- Tuned core blockchain constants and limits to meet desired inflation target, now a new block is produced every 6-8 seconds. **[Blockchain]**
- Introduced Verifiable Delay Function (VDF) as a flood protection on the network layer. **[Network]**
- Moved automatic re-staking from Wallet to Node, now no cold keys are required to run Node. **[Wallet]** **[Node]**.
- Reworked payment history and transaction tracking to handle various corner cases. **[Wallet]**
- Re-arranged data directory layout and changed default path for configuration. **[Wallet]**
- Added `--data-dir`, `--log-config`, `--api-endpoint`, `-v`/`-vv` command-line. **[Node]**.
- Improved usability of WebSocket API and command-line client. **[API]** **[CLI]**

- Fixed more than 100 bugs and problems, see [Sprint 20](https://github.com/stegos/stegos/milestone/21?closed=1) and [Sprint 21](https://github.com/stegos/stegos/milestone/22?closed=1) on GitHub.

See the full list of fixed bugs 
Upgrading from Mainnet Preview 3 is not supported - please start from a clean directory without old databases and keys.

### Installation

#### Running Node

Download and run Stegos Node.

**Linux 64-bit:**

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.11/stegosd-linux-x64 -o stegosd
chmod a+x stegosd
./stegosd
```

**macOS 64-bit:**

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.11/stegosd-macos-x64 -o stegosd
chmod a+x stegosd
./stegosd
```

On the first start, the node will create a new wallet. Please create a strong password and save it in a safe place. This password is used locally to encrypt your data on the disk. There is no password recovery mechanism.

The following files and directories will be created:

- `wallet.pkey` - Wallet Public Key (Address) in Base58 format
- `wallet.skey` - Wallet Secret Key.
- `network.pkey` - Network Public Key in HEX format
- `network.skey` - Network Secret Key.
- `data/chain/` - Blockchain Database.
- `data/wallet/` - Wallet Database.
- `api_token.txt` - API Token need to connect to Node API.

After creation of a new wallet, the node will start synchronizing with the network and print a lot of `INFO` messages with debugging information regarding synchronization status. 

#### Connecting to Node

Download and run a command-line client.

**Linux 64-bit:**

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.10/stegos-linux-x64 -o stegos
chmod a+x stegos
./stegos
```

**macOS 64-bit**:

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.10/stegos-macos-x64 -o stegos
chmod a+x stegos
./stegos
```

The command-line client will try to connect to local node and print `stegos>` prompt. To get help enter `help` command at the prompt. By default, the client reads API token from `api_token.txt` file in the current directory and tries to connect to default (`127.0.0.1:3145`) Node address. Please see `stegos --help` to override these options.

### Feedback

Please join us on [Telegram Chat](https://t.me/stegos4privacy) to get test tokens and let us know your thoughts.
Subscribe to official [Telegram Channel](https://t.me/stegos4privacy_official) for the latest news.