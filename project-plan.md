# Stegos Testnet Project Plan

----------
# MVP

*In-memory PoS blockchain prototype, no transaction pooling, persistence and new node bootstrap*

**Milestone Features**

- ~~Creating and sending simple confidential transactions using node’s REPL~~
- ~~Validators group formation~~
- ~~Validators group leader elections~~
- ~~Verification of transactions~~ ~~and blocks~~
- ~~Sealing transactions into a block~~ ~~using pBFT and Collective Signing~~
- ~~Processing of incoming sealed blocks~~
- ~~(in-memory) Blockchain pruning~~
----------
## MVP Sprint 7: MVP Finalization

January, 1st — January, 14th

| **TASK**                                                             | **GITHUB**                                          | **COMMENTS**                                                          | **RESP** |
| -------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------- | -------- |
| -[x] ~~Research Staking/Unstaking/Slashing/Jackpot~~                      | [#277](https://github.com/stegos/stegos/issues/277) | *Design how staking/unstaking, slashing and Jackpot work*             | VL       |
| -[x] ~~Consensus (CoSi over pBFT)~~                                       | [#47](https://github.com/stegos/stegos/issues/47)   |                                                                       | RT/DM    |
| [x] ~~Validator Group Formation~~                                        | [Link](https://github.com/stegos/stegos/issues/38)  | Implement algorithm from https://twist.com/a/39362/ch/93753/t/633159/ | VM       |
| [x] ~~Amazon Infrastructure~~                                        |                                                     |                                                                       | EC       |
| [x] Readable logs                                                    | [Link](https://github.com/stegos/stegos/issues/221) | Improve log output to for the end user and demo                       | RT       |
| [x] Screencast Demo for Marketing                                    |                                                     | Video that can be posted to Stegos Discord                            | RT       |
| [ ] Actualize Yellow Paper - fees, staking/unstaking, uncloaked UTXO |                                                     |                                                                       | *DM/VL*  |

----------
# Milestone 2: Testnet-1

*Private, confidential and scalable blockchain with PoS consensus (ready for testing)*

**Milestone Features**

- Blockchain Persistency
- Safe storage and retrieval of keys
- Essential PoS transactions: Stake/Unstake/Slash
- Jackpot Lottery
- Node Join/Bootstrap
- Untraceable transactions via transaction pooling

## <a name="testnet8"></a> TestNet Sprint 8

🔗 [Issues](https://github.com/stegos/stegos/milestone/9)

🗓️ January, 14th — January, 28th

| **TASK** | **ISSUES** | **RESP** |
| --- | --- | --- |
| ✅ ValueShuffle: Diffie-Hellman | [#329](https://github.com/stegos/stegos/issues/329) | DM |
| 🔴 ValueShuffle: DiceMix | [#66](https://github.com/stegos/stegos/issues/66) | DM |
| ✅ <s>Consensus & VGF Bug Fixing</s> | [Issues 1](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Aconsensus) [Issues 2](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Agroup_formation) | VM |                                                                
| ✅ <s>Staking and Unstaking</s> | [#53](https://github.com/stegos/stegos/issues/53) | RT |
| ✅ <s>Implement block reward</s> | [#330](https://github.com/stegos/stegos/issues/330) | RT |
| 🔴 Blockchain Persistence | [#8](https://github.com/stegos/stegos/issues/8) | EC, RT |
| ✅ <s>Update to the latest version of libp2p</s> | [#322](https://github.com/stegos/stegos/issues/322) | EC|
| ✅ <s>Implement Simulated Unicast Messaging</s> | [#161](https://github.com/stegos/stegos/issues/161) | EC|
| 🔴 Bootstrap a new node | [#61](https://github.com/stegos/stegos/issues/61) |RT |
| ✅ <s>ValueShuffle: Transaction Pool Facilitator Election</s> | [#62](https://github.com/stegos/stegos/issues/62) | VM |
| ✅ <s>ValueShuffle: Transaction Pool Formation</s> | [#63](https://github.com/stegos/stegos/issues/63)| VM |
| ✅ <s>Blockchain monetary balance validation</s> | [#275](https://github.com/stegos/stegos/issues/275)| RT, VL |
| 🔴 Research fork resolution | | VL |
| 🔴 Research if we should use Boneh’s batcheable accumulators | | DM, VL |

----------

## <a name="testnet9"></a> TestNet Sprint 9

🗓️ January, 29th — February, 8th

🔗 [Issues](https://github.com/stegos/stegos/milestone/10)

| **TASK** | **ISSUES** | **RESP** |
| --- | --- | --- |
| ✅ Fork resolution (research) | | VL |
| Slashing (research) | | VL |
| ✅ ValueShuffle: DiceMix | [#66](https://github.com/stegos/stegos/issues/66) | DM |
| ✅ ValueShuffle: Super-trasaction formation and broadcast | [#328](https://github.com/stegos/stegos/issues/328) | DM |
| ✅ Remove Data UTXO | [#392](https://github.com/stegos/stegos/issues/392) | RT |
| 🔴 Skeleton for Functional Tests | [Link](https://github.com/stegos/stegos/labels/functional%20testing) | ?? |
| 🔴 TX processing Functional Tests | [#394](https://github.com/stegos/stegos/issues/394) | RT |
| 🔴 Block processing Functional Tests  | [#391](https://github.com/stegos/stegos/issues/391) | RT |
| 🔴 Group Formation Functional Tests | ?? | VM |
| ✅ Minimal Working Persistency | [#8](https://github.com/stegos/stegos/issues/8) | VM |
| ✅ Bootstrap | [#61](https://github.com/stegos/stegos/issues/61) | RT |
| ✅ Peer Store | [#380](https://github.com/stegos/stegos/issues/380) | EC |
| ✅ Node Discovery | [#381](https://github.com/stegos/stegos/issues/381) | EC |
| ✅ Real Unicast Messaging | [#161](https://github.com/stegos/stegos/issues/161) | EC |
| 🔴 Tracking Peer State | [#382](https://github.com/stegos/stegos/issues/382) | EC |

----------

## <a name="testnet10"></a> TestNet Sprint 10

🗓️ February, 11th — February, 22th

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| Finalize bootstrap implementation | ?? | VM |
| Finalize unicast implementation | [#427](https://github.com/stegos/stegos/issues/427) | EC |
| Export applications metrics | [#16](https://github.com/stegos/stegos/issues/16) | ??? |
| Tests && Bugfixes for TX processing | [#394](https://github.com/stegos/stegos/issues/394) | RT |
| Tests && Bugfixes for Block processing | [#391](https://github.com/stegos/stegos/issues/391) | RT |
| Tests && Bugfixes for Consensus  | | ?? |
| Tests && Bugfixes for VRF | ?? | VM |
| Tests && Bugfixes for Bootstrap | ?? | VM |
| Tests && Bugfixes for Persistency | ?? | VM |
| Run Clippy && Cargo Audit | | ??? |
| REPL and Wallet Enhancements | [Link](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Awallet) | RT |
| Multiple transactions in a row | [#304](https://github.com/stegos/stegos/issues/304) | RT |
| Limit the maximum size of block | [#45](https://github.com/stegos/stegos/issues/45) | RT |
| Metrics collection and processing (Logstash, Prometheus, Grafana) || EC |
| Logs collection and processing (ElasticSearch, Filebeat, Kibana, etc.) || EC |
| Deploy TestNet on Amazon || EC |
| Hardcode bootstrap nodes in the binary || ??? |
| Update README.md || ??? |
| Fix docker image | [#427](https://github.com/stegos/stegos/issues/427) | EC |
| Publish static binaries (Linux and macOS) || EC |

----------

## <a name="testnet11"></a> TestNet Sprint 11

🗓️ February, 25th — March, 05th

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| Fast startup from the disk | | VM |
| TX Pool Formation Functional Tests | | VM |
| Slashing (implementation) | [#51](https://github.com/stegos/stegos/issues/51) | ??? |
|  DDoS protection | | ??? |
|  Stress Testing | | ??? |
|  Deploy on Amazon | | ??? |
| Tracking Peer State | [#382](https://github.com/stegos/stegos/issues/382) | EC |
| Research how wallet can identify successful transaction | [#304](https://github.com/stegos/stegos/issues/304) 
| Encrypt Keys on Disk | [#384](https://github.com/stegos/stegos/issues/384) | ??? |
| Integration testing via HTTP API + Metrics || ??? |

----------