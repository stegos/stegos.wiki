Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure.

This is a first preview release of upcoming Stegos mainnet. This preview version is considered mostly feature-complete. All core features have been implemented, yet some improvements and bug fixes need to be made for the final release.

### New in Stegos v0.9:

See previous [releases](https://github.com/stegos/stegos/releases) and [the project plan](https://github.com/stegos/stegos/wiki/project-plan#sprint17) for additional information.

### Installation

If you upgrading from the previous release, please reset your blockchain database first:

```
rm -rf database/
```

#### Linux 64-bit:

Start Stegos Node (stegosd):

```bash
curl -L https://github.com/stegos/stegos/releases/download/v0.9/stegosd-linux-x64 -o stegosd
chmod a+x stegos
./stegosd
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