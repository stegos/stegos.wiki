The Stegos developers occasionally put out hotfixes between major releases. These are usually put out because a bug needs fixing, but these hotfixes also include updates to the UI and other improvements which there's no point sitting on since we need to put out a release anyway.

We recommend applying hotfixes as soon as possible. Releases will be announced on Telegram, and you'll also receive a notification in your OS (provided these aren't blocked). The following instructions explain how to apply the hotfix to the GUI and CLI versions of the wallet.

## GUI Wallet

If you're running the GUI wallet, applying a hotfix is simple: just head to the [wallet release page](https://github.com/stegos/stegos-wallet/releases), download the latest version for your operating system, and install it. Your wallet will automatically be updated, and all your accounts will be preserved, so there's no need to delete the chain data or back up your wallets. (But you should have backed up anyway!!!)

## CLI Wallet / Node

For users who are staking, the process of applying a hotfix is a little more complicated, because you need to stop staking before updating.

1. Download the new version of the node and CLI client from the [release page](https://github.com/stegos/stegos/releases).

2. With the old version of the node running, use the `disable staking` command to temporarily disable your stake.

3. Shut down the old version of the node by pressing Ctrl + C or shutting down your computer.

4. Extract the new version of the node to the same folder as the old version, and run it.

Don't worry: provided you apply the hotfix and run the new version of the node quickly, you should not lose eligibility for the validator service award.