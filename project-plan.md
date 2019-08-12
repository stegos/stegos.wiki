# <a name="plan"></a>Stegos Project Plan

| 📝 **Sprint**      | 🗓️ **DATES** | 🏷️ **RELEASE** |
| --------------- | ----------| ------------|
| **[Sprint #7](#sprint7)**  | 2019-01-01 - 2019-01-11 | v0.0 - MVP |
| **[Sprint #8](#sprint8)**  | 2019-01-14 - 2019-01-25 | - |
| **[Sprint #9](#sprint9)**  | 2019-01-28 - 2019-02-08 | - |    
| **[Sprint #10](#sprint10)**  | 2019-02-11 - 2019-02-22 | [v0.1 - Testnet 1](https://github.com/stegos/stegos/releases/tag/v0.1) |
| **[Sprint #11](#sprint11)**  | 2019-02-25 - 2019-03-08 | [v0.2 - Testnet 2](https://github.com/stegos/stegos/releases/tag/v0.2) | 
| **[Sprint #12](#sprint12)**  | 2019-03-11 - 2019-03-22 | [v0.3 - Testnet 3](https://github.com/stegos/stegos/releases/tag/v0.3) |
| **[Sprint #13](#sprint13)**  | 2019-03-25 - 2019-04-05 | [v0.4 - Testnet 4](https://github.com/stegos/stegos/releases/tag/v0.4) |
| **[Sprint #14](#sprint14)**  | 2019-04-08 - 2019-04-19 |  [v0.5 - Testnet 5](https://github.com/stegos/stegos/releases/tag/v0.5) |
| **[Sprint #15](#sprint15)**  | 2019-04-22 - 2019-05-03 | [v0.6 - Testnet 6](https://github.com/stegos/stegos/releases/tag/v0.6) |
| **[Sprint #16](#sprint16)**  | 2019-05-06 - 2019-05-17 | [v0.7 - Testnet 7](https://github.com/stegos/stegos/releases/tag/v0.7) |
| **[Sprint #17](#sprint17)**  | 2019-05-20 - 2019-06-03 | [v0.8 - Mainnet Preview 1](https://github.com/stegos/stegos/releases/tag/v0.8) |
| **[Sprint #18](#sprint18)**  | 2019-06-03 - 2019-06-17 | [v0.9 - Mainnet Preview 2](https://github.com/stegos/stegos/releases/tag/v0.9) |
| **[Sprint #19](#sprint19)**  | 2019-06-17 - 2019-07-01 | [v0.10 - Mainnet Preview 3](https://github.com/stegos/stegos/releases/tag/v0.10) |
| **[Sprint #20](#sprint20)**  | 2019-07-01 - 2019-07-15 | - |
| **[Sprint #21](#sprint21)**  | 2019-07-15 - 2019-08-05 | [v0.11 - Mainnet Preview 4](https://github.com/stegos/stegos/releases/tag/v0.11) |
| **[Sprint #22](#sprint22)**  | 2019-08-05 - 2019-08-19 | Mainnet v1.0 |

## <a name="sprint7"></a> Sprint #7 - MVP

<a href="#plan">Back to the top</a>

🗓️ 2019-01-01 - 2019-01-11

🔗 [Issues](https://github.com/stegos/stegos/milestone/8)

*In-memory PoS blockchain prototype, no transaction pooling, persistence and new node bootstrap*

- ✅ Creating and sending simple confidential transactions using node’s REPL
- ✅ Validators group formation
- ✅ Validators group leader elections
- ✅ Verification of transaction and blocks
- ✅ Sealing transactions into a block using pBFT and Collective Signing
- ✅ Processing of incoming sealed blocks
- ✅ (in-memory) Blockchain pruning

| **TASK**                                                             | **GITHUB**                                          | **COMMENTS**                                                          | **RESP** |
| -------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------- | -------- |
| ✅ Research Staking/Unstaking/Slashing/Jackpot                      | [#277](https://github.com/stegos/stegos/issues/277) | *Design how staking/unstaking, slashing and Jackpot work*             | VL       |
| ✅ Consensus (CoSi over pBFT)                                       | [#47](https://github.com/stegos/stegos/issues/47)   |                                                                       | RT/DM    |
| ✅ Validator Group Formation                                        | [Link](https://github.com/stegos/stegos/issues/38)  | Implement algorithm from https://twist.com/a/39362/ch/93753/t/633159/ | VM       |
| ✅ Amazon Infrastructure                                        |                                                     |                                                                       | EC       |
| ✅ Readable logs                                                    | [Link](https://github.com/stegos/stegos/issues/221) | Improve log output to for the end user and demo                       | RT       |
| ✅ Screencast Demo for Marketing                                    |                                                     | Video that can be posted to Stegos Discord                            | RT       |
| 🔴 Actualize Yellow Paper - fees, staking/unstaking, uncloaked UTXO |                                                     |                                                                       | *DM/VL*  |

## <a name="sprint8"></a> Sprint 8

<a href="#plan">Back to the top</a>

🔗 [Issues](https://github.com/stegos/stegos/milestone/9)

🗓️ 2019-01-14 - 2019-01-25

| **TASK** | **ISSUES** | **RESP** |
| --- | --- | --- |
| ✅ ValueShuffle: Diffie-Hellman | [#329](https://github.com/stegos/stegos/issues/329) | DM |
| 🔴 ValueShuffle: DiceMix | [#66](https://github.com/stegos/stegos/issues/66) | DM |
| ✅ Consensus & VGF Bug Fixing | [Issues 1](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Aconsensus) [Issues 2](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Agroup_formation) | VM |                                                                
| ✅ Staking and Unstaking | [#53](https://github.com/stegos/stegos/issues/53) | RT |
| ✅ Implement block reward | [#330](https://github.com/stegos/stegos/issues/330) | RT |
| 🔴 Blockchain Persistence | [#8](https://github.com/stegos/stegos/issues/8) | EC, RT |
| ✅ Update to the latest version of libp2p | [#322](https://github.com/stegos/stegos/issues/322) | EC|
| ✅ Implement Simulated Unicast Messaging | [#161](https://github.com/stegos/stegos/issues/161) | EC|
| 🔴 Bootstrap a new node | [#61](https://github.com/stegos/stegos/issues/61) |RT |
| ✅ ValueShuffle: Transaction Pool Facilitator Election | [#62](https://github.com/stegos/stegos/issues/62) | VM |
| ✅ ValueShuffle: Transaction Pool Formation | [#63](https://github.com/stegos/stegos/issues/63)| VM |
| ✅ Blockchain monetary balance validation | [#275](https://github.com/stegos/stegos/issues/275)| RT, VL |
| 🔴 Research fork resolution | | VL |
| 🔴 Research if we should use Boneh’s batcheable accumulators | | DM, VL |

----------

## <a name="sprint9"></a> Sprint 9

<a href="#plan">Back to the top</a>

🗓️ 2019-01-28 - 2019-02-08

🔗 [Issues](https://github.com/stegos/stegos/milestone/10)

| **TASK** | **ISSUES** | **RESP** |
| --- | --- | --- |
| ✅ Fork resolution (research) | | VL |
| Slashing (research) | | VL |
| ✅ ValueShuffle: DiceMix | [#66](https://github.com/stegos/stegos/issues/66) | DM |
| 🔴 ValueShuffle: Super-trasaction formation and broadcast | [#328](https://github.com/stegos/stegos/issues/328) | DM |
| ✅ Remove Data UTXO | [#392](https://github.com/stegos/stegos/issues/392) | RT |
| 🔴 Skeleton for Functional Tests | [Link](https://github.com/stegos/stegos/labels/functional%20testing) | ?? |
| 🔴 TX processing Functional Tests | [#394](https://github.com/stegos/stegos/issues/394) | RT |
| 🔴 Block processing Functional Tests  | [#391](https://github.com/stegos/stegos/issues/391) | RT |
| 🔴 Group Formation Functional Tests | ?? | VM |
| ✅ Minimal Working Persistency | [#8](https://github.com/stegos/stegos/issues/8) | VM |
| ✅ Bootstrap | [#61](https://github.com/stegos/stegos/issues/61) | VM |
| ✅ Peer Store | [#380](https://github.com/stegos/stegos/issues/380) | EC |
| ✅ Node Discovery | [#381](https://github.com/stegos/stegos/issues/381) | EC |
| ✅ Real Unicast Messaging | [#161](https://github.com/stegos/stegos/issues/161) | EC |
| 🔴 Tracking Peer State | [#382](https://github.com/stegos/stegos/issues/382) | EC |

----------

## <a name="sprint10"></a> Sprint 10 - v0.1 - Testnet 1

<a href="#plan">Back to the top</a>

🗓️ 2019-02-11 - 2019-02-22

🏷️ [v0.1 - Testnet 1](https://github.com/stegos/stegos/releases/tag/v0.1)

🔗 [Issues](https://github.com/stegos/stegos/milestone/11)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Finalize bootstrap implementation | ?? | VM |
| 🔴 Finalize unicast implementation | [#427](https://github.com/stegos/stegos/issues/427) | EC |
| ✅ Tests && Bugfixes for TX processing | [#394](https://github.com/stegos/stegos/issues/394) | RT |
| 🔴 Tests && Bugfixes for Block processing | [#391](https://github.com/stegos/stegos/issues/391) | RT |
| ✅ Tests && Bugfixes for VRF | [#444](https://github.com/stegos/stegos/issues/444) | VM |
| 🔴 Tests && Bugfixes for Consensus | [#273](https://github.com/stegos/stegos/issues/273) | VM |
| 🔴 Tests && Bugfixes for Bootstrap && Persistency | [#447](https://github.com/stegos/stegos/issues/447) | VM |
| ✅ Add Cargo Audit | [#227](https://github.com/stegos/stegos/issues/227)  | VM |
| 🔴 Add Clippy | [#355](https://github.com/stegos/stegos/issues/355)  | VM |
| ✅ REPL and Wallet Enhancements | [Link](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Awallet) | RT |
| 🔴 Multiple transactions in a row | [#304](https://github.com/stegos/stegos/issues/304) | RT |
| 🔴 Limit the maximum size of block | [#45](https://github.com/stegos/stegos/issues/45) | RT |
| 🔴 Export applications metrics | [#16](https://github.com/stegos/stegos/issues/16) | ??? |
| ✅ Metrics collection and processing (Logstash, Prometheus, Grafana) || EC |
| ✅ Logs collection and processing (ElasticSearch, Filebeat, Kibana, etc.) || EC |
| ✅ Deploy TestNet on Amazon || EC |
| ✅ Hardcode bootstrap nodes in the binary | [#449](https://github.com/stegos/stegos/issues/449) | RT/EC |
| ✅ Update README.md | [#338](https://github.com/stegos/stegos/issues/448) | RT/EC |
| ✅ Fix docker image | [#432](https://github.com/stegos/stegos/issues/432) | EC |
| ✅ Publish static binaries (Linux and macOS) || EC |
|----------|--------|--------|
| 🔴 ValueShuffle - PoC | [#205](https://github.com/stegos/stegos/issues/205) | DM |

----------

## <a name="sprint11"></a> Sprint 11 - v0.2 - Testnet 2

<a href="#plan">Back to the top</a>

🗓️ 2019-02-25 - 2019-03-08

🏷️ [v0.2 - Testnet 2](https://github.com/stegos/stegos/releases/tag/v0.2)

🔗 [Issues](https://github.com/stegos/stegos/milestone/12)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Fix chain loader | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Abootstrap+%3A"Sprint+11+-+Testnet+2") | VM, RT |
| ✅ Fix VGF && leader election | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Avrf+milestone%3A"Sprint+11+-+Testnet+2") | VM |
| ✅ Add monitoring metrics | [link](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=label%3Amonitoring+milestone%3A"Sprint+11+-+Testnet+2") | EC, RT |
| ✅/🔴 Improve debug logging  | [link](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=label%3Alogging+milestone%3A"Sprint+11+-+Testnet+2") | RT |
| ✅ Value Shuffle PoC | [#205](https://github.com/stegos/stegos/issues/205) | DM/RT |
| ✅ Link binaries statically | [#508](https://github.com/stegos/stegos/issues/508) | RT |
| ✅ Add debug commands to REPL | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Aconsole+milestone%3A"Sprint+11+-+Testnet+2") | RT |
| ✅ Remove blocks from the memory | [#545](https://github.com/stegos/stegos/issues/545) | VM |
| 🔴 Fix memory leaks | [#534](https://github.com/stegos/stegos/issues/534) | VM |
| 🔴 Prepare a new demo video |  | RT |
| ✅ Research slashing |  | VL |

----------

## <a name="sprint12"></a> Sprint 12 - v0.3 - TestNet 3

<a href="#plan">Back to the top</a>

🗓️ 2019-03-11 - 2019-03-22

🏷️ [v0.3 - Testnet 3](https://github.com/stegos/stegos/releases/tag/v0.3)

🔗 [Issues](https://github.com/stegos/stegos/milestone/13)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Investigate out-of-sync nodes on devnet     |            | VM |
| ✅ ValueShuffle Stabilization | [issues](https://github.com/stegos/stegos/issues?q=is%3Aopen+is%3Aissue+label%3A%22value+shuffle%22+milestone%3A%22Sprint+12+-+Testnet+3%22) | DM |
| ✅ New Randomness Algorithm | [issues](https://github.com/stegos/stegos/issues?q=is%3Aopen+is%3Aissue+label%3Arandhound) | VM |
| ✅ New Group Formation Algorithm | [issues](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+milestone%3A%22Sprint+12+-+Testnet+3%22+label%3A%22group+formation%22+) | VM |
| ✅ New Leader Election Algorithm | [issues](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Aelection+milestone%3A%22Sprint+12+-+Testnet+3%22) | VM |
| 🔴 View Changes |  | VM |
| ✅ Update to libp2p <s>0.4</s>^W0.5 | [issues](https://github.com/stegos/stegos/issues/573) | EC |
| ✅ Fix memory leaks | [issues](https://github.com/stegos/stegos/issues/534) | EC |
| ✅ <s>Research</s>Implement Uncloaked UTXO | | DM |
| 🔴 Unicast messages encryption | | EC |
| 🔴 DHT-based routing | | EC |
| 🔴 Real Unicast | [issues](https://github.com/stegos/stegos/issues/427) | EC |
| 🔴 Test cases for block validation | [issues](https://github.com/stegos/stegos/issues/394) | RT |
| ✅ Research Token Distribution | | ?? |
| 🔴 Research Stress Testing | | ?? |
| | | |
| ✅ Autocommit for pBFT Consensus | [issue](https://github.com/stegos/stegos/issues/539) | RT |
| ✅ Basic Test Cases for pBFT Consensus | [issue](https://github.com/stegos/stegos/issues/539) | RT |
| ✅ Stegos Pubsub Based on Floodsub | | EC |
| ✅ Connection Handshake | | EC |
| ✅ Rollback of Monetary Blocks | [issue](https://github.com/stegos/stegos/issues/629) | RT |
| ✅ Research Jackpot | | VL |
| ✅ Research RE | | VL |
| ✅ Research ValueShuffle Bots | | VL |

## <a name="sprint13"></a> Sprint 13 - v0.4 - TestNet 4

<a href="#plan">Back to the top</a>

🗓️ 2019-03-25 - 2019-04-05

🏷️ [v0.4 - Testnet 4](https://github.com/stegos/stegos/releases/tag/v0.4)

🔗 [Issues](https://github.com/stegos/stegos/milestone/14)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Investigate packet loss in libp2p  | [issue](https://github.com/stegos/stegos/issues/665) | EC |
| ✅ View Changes for Micro Blocks  | [issue](https://github.com/stegos/stegos/issues/654) | VM |
| ✅/🔴 View Changes for Key Blocks | [issue](https://github.com/stegos/stegos/issues/666) | VM |
| ✅/🔴 Determine Epoch Length && Block Time | [issue](https://github.com/stegos/stegos/issues/667) | RT/EC |
| ✅ HashCash Algorithm | [issue](https://github.com/stegos/stegos/issues/668) | DM |
| ✅ RaptorQ Encoder/Decoder | | DM |
| ✅ Kademlia Table && Kademlia Protocol  | | EC |
| 🔴 DHT Delivery for Unicast | | EC |
| ✅ Unicast Messages Encryption | [issue](https://github.com/stegos/stegos/issues/671) | EC |
| ✅ <s>HTTP</s>WebSocket API for Wallet | [issue](https://github.com/stegos/stegos/issues/46) | RT |
| 🔴 Value Shuffle Bots |  | RT |
| 🔴 Rollback of Monetary Transactions in Wallet | | RT |
| 🔴 Multiple Transactions In Row | [issue](https://github.com/stegos/stegos/issues/304) | RT |
| ✅ Research Restaking | | VL |
| 🔴 Research Stress Testing | | RT |
| 🔴 Test cases for block validation | [issue](https://github.com/stegos/stegos/issues/394) | RT |
| | | |
| ✅ Restaking: BLS signature in StakeUTXO | [issue](https://github.com/stegos/stegos/issues/678) | DM |
| ✅ Synchronization Status for Bootstrap | [issue](https://github.com/stegos/stegos/issues/687) | RT |
| ✅ Key Crypto Primitives | [issue](https://github.com/stegos/stegos/issues/384) | DM |

----------

## <a name="sprint14"></a> Sprint 14 - v0.5 - Testnet 5

🗓️ 2019-04-08 - 2019-04-19

🏷️ [v0.5 - Testnet 5](https://github.com/stegos/stegos/releases/tag/v0.5)

🔗 [Issues](https://github.com/stegos/stegos/milestone/15)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ View Changes for Key Blocks 2 | [link](https://github.com/stegos/stegos/issues/666) | VM |
| ✅ WebSocket API for Wallet (Extensions) | | RT |
| ✅ Fork Resolution | [link](https://github.com/stegos/stegos/issues/314) | RT |
| ✅ Rollback of Monetary Transactions in Wallet | | RT |
| ✅ Stabilize Consensus (Tests && Bug Fixes) | | VM |
| 🔴 Limit the Number of Outputs in a Block | | RT |
| ✅/🔴 Stress Testing: Load Generator | | VM |
| 🔴 Determine Epoch Length && Block Time | [link](https://github.com/stegos/stegos/issues/667) | RT/EC |
| ✅ DHT Delivery for Unicast | | EC |
| ✅/🔴 Integrate HashCash | | EC |
| ✅ Stabilize Network (Tests && Bug Fixes) | | EC |
| 🔴 Service Awards | | ?? |
| 🔴 Stress Testing: Multiple Regions | | EC |
| 🔴 Key Encryption on the Disk | | ?? |
| ✅ Research xPIR |  | DM |
| | | |
| ✅/🔴 Split 1 STG to 1_000_000 Units (Satoshi) | [link](https://github.com/stegos/stegos/issues/763) | RT |
| 🔴 Slashing | | RT |

----------

## <a name="sprint15"></a> Sprint 15 - v0.6 - Testnet 6

<a href="#plan">Back to the top</a>

🗓️ 2019-04-22 - 2019-05-03

🏷️ [v0.6 - Testnet 6](https://github.com/stegos/stegos/releases/tag/v0.6)

🔗 [Issues](https://github.com/stegos/stegos/milestone/16)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Split 1 STG to 1_000_000 Units (microSTG) | [link](https://github.com/stegos/stegos/issues/763) | RT |
| 🔴 Service Awards | | VM |
| 🔴 Slashing | | VM |
| ✅ Integrate HashCash | | EC |
| ✅ Restaking: separate PBC keys from wallet keys | | RT |
| ✅ Restaking: basic | | RT |
| 🔴 Restaking: change PBC keys | | RT |
| ✅ Key Encryption on the Disk | | RT |
| 🔴 Multiple Transactions In Row | [link](https://github.com/stegos/stegos/issues/304) | RT |
| ✅ Stress Testing: Load Generator | | VM |
| ✅/🔴 ValueShuffle: Bots | | VM or RT |
| ✅ Blockchain Constants: Number of Outputs in a Block | | RT |
| 🔴 Blockchain Constants: Epoch Length && Block Time | [link](https://github.com/stegos/stegos/issues/667) | RT/EC 
| 🔴 ValueShuffle: Multiple Epochs | | VM or RT |
| 🔴 Stress Testing: Large Number of Nodes | | EC |
| 🔴 Stress Testing: Network Messages | | EC |
| 🔴 Stress Testing: Packet Delay and Loss | | EC |
| 🔴 Stress Testing: Multiple Regions | | EC |
| 🔴 Proof of UTXO Construction | | RT |
| | | |
| ✅ Wallet 24-Word Recovery | | RT |
| ✅ <s>Signatures for all UTXO</s> | | DM |


----------

## <a name="sprint16"></a> Sprint 16 - v0.7 - Testnet 7

<a href="#plan">Back to the top</a>

🗓️ 2019-05-06 - 2019-05-17

🏷️ [v0.7 - Testnet 7](https://github.com/stegos/stegos/releases/tag/v0.7)

🔗 [Issues](https://github.com/stegos/stegos/milestone/17)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Add Transactions to MicroBlocks | | RT |
| 🔴 Compress MicroBlocks to MacroBlocks | | RT |
| ✅ Public Payment UTXO | | DM |
| 🔴 Service Awards | | VM |
| ✅ Slashing | | VM |
| ✅ Rework StakeUTXO | | RT |
| ✅ Restaking: Re-Stake Transaction with PBC keys | | DM |
| 🔴 Change PBC keys: wallet, node | | RT |
| ✅ Change PBC keys: network | | EC |
| ✅ Blockchain Constants | [link](https://github.com/stegos/stegos/issues/667) | | 
| 🔴 Speed up node bootstrap | [link](https://github.com/stegos/stegos/issues/823) | | 
| 🔴 UTXO Time Locking | | RT |
| ✅ ValueShuffle: Multiple Epochs | | VM or RT |
| ✅/🔴 Stress Testing: Multiple Regions | | EC |
| 🔴 Stress Testing: Packet Delay and Loss | | EC |
| 🔴 Stress Testing: Large Number of Nodes | | EC |
| ✅ Check for Stale Connections | | EC |
| ✅ Stress Testing: Deploy TxGenerator | | EC |
| ✅ Use AONT for serialized representation of secrets | | DM |
| ✅ Implement WAU (Wipe After Use) for all secrets | | DM |
----------

## <a name="sprint17"></a> Sprint 17 - v0.8 - Preview 1

<a href="#plan">Back to the top</a>

🗓️ 2019-05-20 - 2019-06-03

🏷️ [v0.8 - Mainnet Preview 1](https://github.com/stegos/stegos/releases/tag/v0.8)

🔗 [Issues](https://github.com/stegos/stegos/milestone/18)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Compress MicroBlocks to MacroBlocks | | RT |
| ✅ Optimize bulletproofs | | DM |
| 🔴 Blockchain Constants | [link](https://github.com/stegos/stegos/issues/667) | RT | 
| 🔴 Speed up node bootstrap | [link](https://github.com/stegos/stegos/issues/823) | RT | 
| ✅ Fix HashCash | | EC |
| ✅ Service Awards | | VM |
| ✅ Rework Fork Resolution | | RT |
| ✅ UTXO Timestamp Locking | | VM |
| ✅ PublicPaymentUTXO: additional tx validation rules  | | VM |
| ✅ PublicPaymentUTXO: support in wallet | | VM |
| ✅/🔴 DDoS Protection: blacklisting and ratelimiting | | EC |
| ✅/🔴 Change PBC keys: wallet, node | | RT |
| ✅/🔴 Stress Testing: Packet Delay and Loss | | EC |
| ✅/🔴 Stress Testing: Large Number of Nodes | | EC |
| 🔴 Persist Payment History in Wallet | |  |
| ✅/🔴 Don't require wallet secret key for validator nodes | | RT |
| 🔴 LRU cache for unpacked UTXO | [link](https://github.com/stegos/stegos/issues/764) |  |
| 🔴 Research Node Auto-update and Hard-forking | | VL |
| 🔴 Variable Fees in Tx | |  |

## <a name="sprint18"></a> Sprint 18 - v0.9 - Mainnet Preview 2

<a href="#plan">Back to the top</a>

🗓️ 2019-06-03 - 2019-06-17

🏷️ [v0.9 - Mainnet Preview 2](https://github.com/stegos/stegos/releases/tag/v0.9)

🔗 [Issues](https://github.com/stegos/stegos/milestone/19)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅/🔴 Speed up BLS | | DM |
| ✅ Improve security of Docker image | | EC |
| ✅ Persistent Tx History in Wallet | | |
| ✅ Persistent Payment Certificates | [link](https://github.com/stegos/stegos/issues/945) | VM |
| ✅ Tune Blockchain Constants | [link](https://github.com/stegos/stegos/issues/667) | RT | 
| ✅ Speed up node bootstrap | [link](https://github.com/stegos/stegos/labels/fast%20bootstrap) | RT | 
| ✅ Integration with Wallet UI | | RT |
| ✅ Base58 for Wallet Key | | EC |
| ✅ WebSocket API Authorization | [link](https://github.com/stegos/stegos/issues/946) | EC |
| ✅ Stress Testing: Tx Generator | | EC |
| ✅ Value Shuffle Cross Epoch | | VM |
| 🔴 Blockchain Tests && Bug Fixes  | [link](https://github.com/stegos/stegos/issues/394) | RT |
| 🔴 Service Awards Tests && Bug Fixes | [link](https://github.com/stegos/stegos/issues/944) | VM |
| 🔴 Slashing Tests && Bug Fixes | [link](https://github.com/stegos/stegos/issues/943) | VM |
| 🔴 Value Shuffle Tests && Bug Fixes  | | VM |
| 🔴 Consensus Tests && Bug Fixes  | [link](https://github.com/stegos/stegos/issues/752) | VM |
| 🔴 Persistency Tests && Bug Fixes  | [link](https://github.com/stegos/stegos/issues/447) | RT |
| 🔴 Stress Testing: Packet Delay and Loss | | EC |
| ✅ Stress Testing: Large Number of Nodes | | EC |
| 🔴 API Tests | | RT |
| ✅ Determine Cluster Configuration for Mainnet | | EC |
| ✅ Changing Wallet Password  | [link](https://github.com/stegos/stegos/issues/940) | RT | 
| ✅ Variable Tx Fees | | RT | 
| ✅ Split log output and CLI | | RT |
| 🔴 Automated Checks (Clippy, Overflow)  | [link](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+milestone%3A%22Sprint+18+%22+label%3Atesting+label%3Abuild+) | EC |
| | | |
| ✅ Study Merkle Mountain Ranges | | VL |

## <a name="sprint19"></a> Sprint 19 - v1.0

<a href="#plan">Back to the top</a>

🗓️ 2019-06-17 - 2019-06-28

🏷️ v0.9 - Mainnet Preview 3

🔗 [Issues](https://github.com/stegos/stegos/milestone/20)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Use Base58 for wallet keys on the disk | | EC |
| ✅ Speed up BLS | | DM |
| ✅/🔴 Finalize blockchain constants | | RT |
| ✅ Add more regular generators | | EC |
| ✅ Add Value Shuffle generator | | EC |
| ✅/🔴 Value Shuffle tests && bug fixes  | | EC, VM |
| ✅ Support Payment Certificates in CLI | | VM |
| ✅ Improve usability of CLI | | RT |
| ✅/🔴 Blockchain tests && bug fixes  | [link](https://github.com/stegos/stegos/issues/394) | RT |
| 🔴 Service Awards tests && bug fixes | [link](https://github.com/stegos/stegos/issues/944) | VM |
| ✅ Consensus tests && bug fixes | [link](https://github.com/stegos/stegos/issues/752) | VM |
| ✅ Slashing tests && bug fixes | [link](https://github.com/stegos/stegos/issues/943) | VM |
| 🔴 Fix transaction tracking in wallet |  | VM |
| <s>🔴 Persistency tests && bug fixes</s>  | [link](https://github.com/stegos/stegos/issues/447) | RT |
| 🔴 API Tests && Bug Fixes | | RT |
| 🔴 Clippy Checks | | EC |
| ✅ Rust Overflow Checks | | RT |
| 🔴 Stress Testing: Packet Delay and Loss | | EC |
| | | |
| ✅ Benchmarks | | RT |
| ✅ Switch to Rust Nightly | | EC, RT |
| ✅ Switch to Curve25519 Dalek | | DM |
| ✅ Fix code coverage on codecov.io | | VM |
| ✅ Speed up synchronization and recovery | | RT |
| ✅/🔴 Wallet tests && bug fixes | | VM |

## <a name="sprint20"></a> Sprint 20

<a href="#plan">Back to the top</a>

🗓️ 2019-07-01 - 2019-07-15

🏷️ -

🔗 [Issues](https://github.com/stegos/stegos/milestone/21)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Multiple Wallets API | | RT |
| ✅ Transaction status tracking in Wallet API |  | RT |
| ✅ Transaction status tracking in Wallet Payment History |  | VM |
| ✅ VDF and Kalman filter for Micro Blocks | | DM |
| ✅ Move Restaking from Wallet to Node | | RT |
| ✅ Set earnings address in Node config | | RT |
| ✅ Finalize blockchain constants | | RT |
| ✅ Seamless Bootstrap | | EC |
| 🔴 Mainnet bootstrap checklist  | | VL |
| ✅ Value Shuffle tests && bug fixes | | EC, VM |
| ✅/🔴 Wallet Tests && Bug Fixes | | VM |
| ✅ Blockchain tests && bug fixes   | [link](https://github.com/stegos/stegos/issues/394) | RT |
| ✅ Service Awards tests && bug fixes | [link](https://github.com/stegos/stegos/issues/944) | VM |
| 🔴 Fix Clippy warning | | EC |
| 🔴 Forward compatibility | | RT |
| | | |
| ✅ Burn smallest UTXO in Wallet | | EC |
| 🔴 Account Names | | RT |

## <a name="sprint21"></a> Mainnet Preview 4

<a href="#plan">Back to the top</a>

🗓️ 2019-07-15 - 2019-08-05

🏷️ [v0.11 - Mainnet Preview 4](https://github.com/stegos/stegos/releases/tag/v0.11)

🔗 [Issues](https://github.com/stegos/stegos/milestone/22)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Finalize VDF for Micro Blocks | | DM, RT |
| ✅ Replace HashCash with VDF | | EC |
| ✅ Stabilize Snowball implementation | | EC, VM, DM, RT |
| ✅ Finalize payment history | | VM |
| ✅ Finalize blockchain constants | | RT, VL |
| ✅ Speed up recovery | | RT |
| ✅ Speed up synchronization | | RT |
| ✅ Improve monitoring metrics | | VM |
| ✅ Re-send transaction on timeout | | RT |
| ✅ Linux CI for Stegos Wallet | | RT |
| ✅ Other tests && bug fixes | | EC, VM, DM, RT |
| ✅ A prototype of Queue Shuffle | | DM |

## <a name="sprint22"></a> Mainnet v1.0

<a href="#plan">Back to the top</a>

🗓️ 2019-08-05 - 2019-08-19

🔗 [Issues](https://github.com/stegos/stegos/milestone/23)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ✅ Stress Testing: run more generators | | EC |
| ✅ Mac CI for Stegos Wallet | | EC |
| Stress Testing: shutdown nodes | | EC |
| Add system monitoring metrics and configure alerts | | EC |
| ✅ Fix panic!() | | RT |
| ✅ Snowball: streamline implementation | | DM, RT |
| Snowball: rework signature collection | | RT, DM |
| Limit  the maximal size of network packet | | EC |  
| ✅/🔴 Fuzzing testing | | VM |
| Forward compatibility design | | RT, VL |
| Speed up wallet recovery | | VM |  
| Streaming protocol for synchronization | | EC |
| Rewrite loader to use streaming protocol | | RT |
| ✅/🔴 Mainnet launch checklist | | RT |
| Fix clippy warnings | | RT |
| Other tests && bug fixes | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Mainnet+v1.0%22) | EC, VM, DM, RT |
| | |
| Initial token distribution | | VL, JR |
| Start API before recovery | | ? |  
| Document API | | RT, EC |

## <a name="sprint23"></a> Mainnet v1.1

<a href="#plan">Back to the top</a>

🗓️ 2019-08-19 - 

🔗 [Issues](https://github.com/stegos/stegos/milestone/23)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| | | 
| Snowball: track unspent UTXO | | VM |
| Windows binaries | | EC, RT |