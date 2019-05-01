Here are the frequently asked questions for Stegos:

## 1. What is Stegos?
- Stegos creates cutting-edge technology that keeps your secrets safe from prying eyes so you feel empowered and secure. The most up to date information can be found in the Project section of our website at http://stegos.co



## 2. Will tokens be distributed to investors after main net or before?
- The tokens will be distributed after mainnet.

## 3. What's the process for creating a wallet and getting the tokens?
- We’ll advise once we have the desktop wallet app ready.

## 4. How is it that the IEO price is way below what presale price was? Is that fair for those who went through all the rebrands?
- It’s determined by the exchange. Check the prices on CELR and etc. The key is that only a small portion of the tokens is sold and that it guarantees an exchange listing.

## 5. Will pruning or non payment transactions such as messaging even be in mainnet?
- We have pruning implemented. You can send zero-payment-value transactions to send messages, this is implemented too. You will need a UI to take advantage of this, though, and we are not going to have a messaging UI for mainnet. It’s something that we’ll develop later.

## 6. What is your ticker name?
- STG

## 7. What is Stego’s Total Emission?
- 1,000,000,000 STG

## 8. What is the Total Tokens for Sale?
- 51.25% (512,500,000 STG)

## 9. What is the difference between re-staking (with validator keys) vs staking (with wallet keys)?
- Validator keys are the keys that validators use to seal blocks. Wallet keys are used to sign transactions. The same type of keys that are used to seal blocks also are used to re-stake validator  stakes. Wallet keys are needed only when you create or withdraw stakes, or send tokens to someone. Wallet keys not needed for sealing blocks or participating in the consensus.

## 10. Can you not sign a special transaction from a cold wallet then use that to start up your node on the server?
- The wallet keys are needed for the validator only when he wants to stake and un-stake. Re-staking is done using validator (pbc) keys.

## 11. What other projects to you do to decouple the ownership of the actual tokens separate to staking management so if your VPS gets hacked, the hacker can’t actually get to the tokens?
- You can have as many wallets as you want. A wallet is a pair of keys, public and private. You just need to bring up your node using the same wallet that you posted the stake from. Now, any awards, block rewards and fees will also accrue in this wallet. Stegos will make sure to have a way for the node to forward any tokens sent to this wallet to some other address that you will configure when bringing up the node. This way then, the node wallet can always stay empty.

## 12. If a node goes accidentally offline for a bit what then happens?
- Not much. If you miss your turn at being a validators, then you don’t participate in the current validator service award. Just bring your node back up, then it will sync and you are as good as new.

## 13. What are the slashing rules?
- You get slashed for creating forks, invalid blocks and transactions, basically. Will publish this in the project’s FAQ. 

## 14. What is the Total Distribution?
 
51.25% - Sold to the public
16.75% - Development
10%    - Team
10%    - Reserve, 
10%    - Marketing & Ecosys
 2%     - Advisers

## 15. How does the Funding work with Stegos?
- Stegos will generate a pre-mine of 1 billion STG tokens. Up to 51.25% of the STG pre-mine may be privately sold to high net-worth individuals and companies to reach a maximum of $30 million. Stegos has already raised $15 million of this target in 2018. Once the mainnet is launched, STG tokens will be sold directly to the general public using the built-in DEX.

## 16. What is Stego's Monetary Policy?
- The STG token emission will start at 14% during the first 4 years and halve every 4 years thereafter.

## 17. Who is the team behind Stegos?
- The Stegos team doesn't just bring blockchain experience to the table (although we have plenty of that, too). With backgrounds in finance, aerospace, and cryptography, the team has a breadth of experience in applying technology to some of the most sensitive challenges facing society. ​​You want to know more about the team? Check them out here: https://github.com/stegos/stegos/wiki/Whitepaper-EN#team

## 18. What is Stegos Funding?
- Stegos will generate a pre-mine of 1 billion STG tokens. Up to 51.25% of the STG pre-mine may be privately sold to high net-worth individuals and companies to reach a maximum of $30 million. Stegos has already raised $15 million of this target in 2018. Once the mainnet is launched, STG tokens will be sold directly to the general public using the built-in DEX.

## 19. How does Stegos protect your Identity?
- Stegos creates cutting-edge technology to keep your secrets safe so you feel empowered and secure.
- Stegos uses stealth addresses and payments to a public key are cloaked with two random values
- It is impossible to link payments to someone by analyzing the blockchain
- Stegos uses the UTXO model, where each UTXO is best understood as a coin
- It's wallet addresses can be used as an identifier or avatar for the purposes of messaging or building a reputation or social score

## 20. Does Stegos has on-chain privacy app store?
- Yes. Stegos has on-chain privacy app store, where details of the apps are stored on the Stegos blockchain itself. 
- The apps themselves must naturally be stored off chain to avoid compromising the compact nature of the Stegos chain
- Each privacy app must create a manifest which includes a description of the app, the URL used to download it and a hash of the app bundle
- The App bundles are signed with the developers’ public key, which allows users to leave on-chain app reviews to rank individual apps and developers

## 21. Is there a private communication integrated within the Stegos app?
- Yes. Private communication integrated within the Stegos app
- Users use their public keys as an identifier, safe in the knowledge that this can be exposed without revealing any links to other users or transactions.
- Messages are transmitted via the fast message bus, ensuring that messages are received almost instantly.
- Users can send a QR code via private chat to initiate an STG transaction. It is also possible to create chat groups and invite people to chats via QR codes

## 22. How can we be sure that our transactions in Stegos are unlinkable, untraceable, and completely confidential?
- Zero-knowledge proofs are the Stegos privacy pillar. Stegos uses zero-knowledge proofs to ensure transaction amounts, among other things, are not visible in the public ledger. For example, although blockchain addresses are represented by random strings, it is currently possible for mapping software to crawl Bitcoin’s ledger for spent and unspent (UTXO) coins, to identify the transactions of a single private key and determine a holder’s total wealth in Bitcoin. ​​ ​​ While non-interactive zero-knowledge proofs do not prevent such transaction graph analyses, they prevent the tracing party from seeing the amounts being transferred. All amounts in Stegos are hidden using cryptographic commitments (Pedersen commitments) and zero-knowledge range proofs (Bulletproofs). Validator stakes and transaction fees are the only exception since these must be visible for blockchain validation to work. 




















