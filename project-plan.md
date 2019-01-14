# Stegos Testnet-1: Project Plan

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
| [x] ~~Research Staking/Unstaking/Slashing/Jackpot~~                      | [#277](https://github.com/stegos/stegos/issues/277) | *Design how staking/unstaking, slashing and Jackpot work*             | VL       |
| [x] ~~Consensus (CoSi over pBFT)~~                                       | [#47](https://github.com/stegos/stegos/issues/47)   |                                                                       | RT/DM    |
| [x] ~~Validator Group Formation~~                                        | [Link](https://github.com/stegos/stegos/issues/38)  | Implement algorithm from https://twist.com/a/39362/ch/93753/t/633159/ | VM       |
| [x] ~~Amazon Infrastructure~~                                        |                                                     |                                                                       | EC       |
| [ ] Readable logs                                                    | [Link](https://github.com/stegos/stegos/issues/221) | Improve log output to for the end user and demo                       | RT       |
| [ ] Screencast Demo for Marketing                                    |                                                     | Video that can be posted to Stegos Discord                            | RT       |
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

## TestNet Sprint 8

January, 14th — January, 27th

| **TASK**                                                      | **GITHUB**                                                                                                                                                                        | **COMMENTS**                                                          | **RESP** |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------- |
| [ ] ValueShuffle: Diffie-Hellman                              | [#329](https://github.com/stegos/stegos/issues/329)                                                                                                                               |                                                                       | DM       |
| [ ] ValueShuffle: DiceMix                                     | [#66](https://github.com/stegos/stegos/issues/66)                                                                                                                                 |                                                                       | DM       |
| [ ] Consensus & VGF Bug Fixing                                | [1](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Aconsensus) [2](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Agroup_formation) |                                                                       | VM       |
| [ ] Staking and Unstaking                                     | [#53](https://github.com/stegos/stegos/issues/53)                                                                                                                                 |                                                                       | RT       |
| [ ] Implement block reward                                    | [#330](https://github.com/stegos/stegos/issues/330)                                                                                                                               |                                                                       | RT       |
| [ ] Blockchain Persistence                                    | [#8](https://github.com/stegos/stegos/issues/8)                                                                                                                                   |                                                                       | EC, RT   |
| [ ] Update to the latest version of libp2p                    | [#322](https://github.com/stegos/stegos/issues/322)                                                                                                                               |                                                                       | EC       |
| [ ] Implement Simulated Unicast Messaging                     | [#161](https://github.com/stegos/stegos/issues/161)                                                                                                                               |                                                                       | EC       |
| [ ] Bootstrap a new node                                      | [#61](https://github.com/stegos/stegos/issues/61)                                                                                                                                 |                                                                       | RT       |
| [ ] ValueShuffle: Transaction Pool Facilitator Election       | [#62](https://github.com/stegos/stegos/issues/62)                                                                                                                                 |                                                                       | VM       |
| [ ] ValueShuffle: Transaction Pool Formation                  | [#63](https://github.com/stegos/stegos/issues/63)                                                                                                                                 |                                                                       | VM       |
| [ ] Blockchain monetary balance validation                    | [#275](https://github.com/stegos/stegos/issues/275)                                                                                                                               | Implement algorithm from https://twist.com/a/39362/ch/95451/t/622814/ | RT, VL   |
| [ ] Research fork resolution                                  |                                                                                                                                                                                   |                                                                       | VL       |
| [ ] Research if we should use Boneh’s batcheable accumulators |                                                                                                                                                                                   |                                                                       | DM, VL   |

----------
## TestNet Sprint 9

February, 10th — February, 25th

| **TASK**                                                                      | **GITHUB**                                                                                   | **COMMENTS** | **RESP** |        |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------ | -------- | ------ |
| [ ] ValueShuffle: Super-trasaction formation and broadcast                    | [#328](https://github.com/stegos/stegos/issues/328)                                          |              | DM       |        |
| [ ] Implement Peer Store, ARP and Unicast Messaging                           |                                                                                              |              | EC       |        |
| [ ] Implement fork resolution                                                 | [#314](https://github.com/stegos/stegos/issues/314)                                          |              |          |        |
| [ ] Encrypt Keys on Disk                                                      |                                                                                              |              |          |        |
| [ ] Slashing                                                                  |                                                                                              |              |          | VM     |
| [ ] Jackpot                                                                   |                                                                                              |              |          |        |
| [ ] Improve REPL and Wallet                                                   | [REPL Wallet](https://github.com/stegos/stegos/issues?q=is%3Aissue+is%3Aopen+label%3Awallet) |              |          |        |
| [ ] Functional tests with mocked network for Leader election, Group formation | [Link](https://github.com/stegos/stegos/labels/functional%20testing)                         |              | VM, EC   | VM, EC |

----------
## TestNet Sprint 10

February, 25th—March, 11th

| **TASK**                                       | **GITHUB** | **COMMENTS** | **RESP** |
| ---------------------------------------------- | ---------- | ------------ | -------- |
| [ ] Bug Fixes                                  |            |              |          |
| [ ] Integration testing via HTTP API + Metrics |            |              |          |

----------
## TestNet Sprint 11

March, 11th - March, 25th

| **EPIC** | **TASK**            | **GITHUB** | **COMMENTS** | **RESP** |
| -------- | ------------------- | ---------- | ------------ | -------- |
| Network  | [ ] DDoS protection |            |              | EC/RT    |
| Runtime  | [ ] Stress Testing  |            |              | EC/RT    |

----------

