# Stegos Project Plan

| 📝 **Sprint**      | 🗓️ **DATES** | 🏷️ **RELEASE** |
| --------------- | ----------| ------------|
| **[Sprint #7](#sprint7)**  | 2019-01-01 - 2019-01-11 | v0.0 - MVP |
| **[Sprint #8](#sprint8)**  | 2019-01-14 - 2019-01-25 | - |
| **[Sprint #9](#sprint9)**  | 2019-01-28 - 2019-02-08 | - |    
| **[Sprint #10](#sprint10)**  | 2019-02-11 - 2019-02-22 | [v0.1 - Testnet 1](https://github.com/stegos/stegos/releases/tag/v0.1) |
| **[Sprint #11](#sprint11)**  | 2019-02-25 - 2019-03-08 | v0.2 - Testnet 2 | 
| **[Sprint #12](#sprint12)**  | 2019-03-11 - 2019-03-22 | v0.3 - Testnet 3 |
| **[Sprint #13](#sprint13)**  | 2019-03-25 - 2019-04-05 | v0.4 - Testnet 4 |
| **[Sprint #14](#sprint14)**  | 2019-04-08 - 2019-04-19 | v0.5 - Testnet 5 |
| **[Sprint #15](#sprint15)**  | 2019-04-22 - 2019-05-03 | v0.6 - Testnet 6 |
| **[Sprint #16](#sprint16)**  | 2019-05-06 - 2019-05-17 | v0.7 - Testnet 7 |
| **[Sprint #17](#sprint17)**  | 2019-05-20 - 2019-05-31 | v0.8 - Testnet 8 |
| **[Sprint #18](#sprint18)**  | 2019-06-03 - 2019-06-14 | v0.9 - Testnet 9 |
| **[Sprint #19](#sprint19)**  | 2019-06-17 - 2019-06-28 | v1.0 - Mainnet 1 |

## <a name="sprint7"></a> Sprint #7 - MVP

January, 1st — January, 14th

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

🔗 [Issues](https://github.com/stegos/stegos/milestone/9)

🗓️ January, 14th — January, 28th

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

🗓️ January, 29th — February, 8th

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

## <a name="sprint10"></a> Sprint 10 - TestNet 0 

🗓️ February, 11th — February, 22th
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

## <a name="sprint11"></a> TestNet Sprint 11

🗓️ February, 25th — March, 07th

🔗 [Issues](https://github.com/stegos/stegos/milestone/12)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| Fix loader | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Abootstrap+milestone%3A%22TestNet+Sprint-11%22) | VM, RT |
| Fix VRF | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Avrf+milestone%3A%22TestNet+Sprint-11%22) | VM |
| Monitoring Metrics | [link](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=label%3Amonitoring+milestone%3A%22TestNet+Sprint-11%22) | EC, RT |
| Improve Logging | [link](https://github.com/stegos/stegos/issues?utf8=%E2%9C%93&q=label%3Alogging+milestone%3A%22TestNet+Sprint-11%22) | RT |
| Improve REPL | [link](https://github.com/stegos/stegos/issues?q=is%3Aopen+label%3Aconsole+milestone%3A%22TestNet+Sprint-11%22) | RT |
| Static Binaries | [#508](https://github.com/stegos/stegos/issues/508) | RT |
| ValueShuffle PoC | [#205](https://github.com/stegos/stegos/issues/205) | DM/RT |
| Remove blocks from memory | [#545](https://github.com/stegos/stegos/issues/545) | VM |
|----------|--------|--------|
| Research Slashing | ??? | ??? |
| Research Jackpot | ??? | ??? |
----------

## <a name="sprint12"></a> TestNet Sprint 12

🗓️ March, 11th - March, 22th

🔗 [Issues](https://github.com/stegos/stegos/milestone/13)

| **TASK**                                       | **ISSUES** | **RESP** |
| ---------------------------------------------- | ---------- | -------- |
| ValueShuffle Tests && BugFixes | TBD | DM |
| Slashing (implementation) | [#51](https://github.com/stegos/stegos/issues/51) | ??? |
| Safe storage and retrieval of keys | [#384](https://github.com/stegos/stegos/issues/384) | RT |
| DDoS protection | | ??? |
| Stress Testing | | ??? |
| Research how wallet can identify successful transaction | [#304](https://github.com/stegos/stegos/issues/304) 
| Encrypt Keys on Disk | [#384](https://github.com/stegos/stegos/issues/384) | ??? |
| Integration testing via HTTP API + Metrics || ??? |
| ---------------------------------------------- | ---------- | -------- |

----------