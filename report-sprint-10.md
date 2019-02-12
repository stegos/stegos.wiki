# Tech report, 2019-02-11

During the last two weeks our development team has been working hard to finalize major features of the upcoming testnet release.

The following tasks were completed in **Sprint 9** (January, 29th — February, 8th):

 - Core: **Blockchain persistency**. Blocks are stored on disk now but no transaction pruning is applied.
 - Core: **Node bootstrap**. A new node can connect to any Stegos nodes to download the blockchain.
 - Core: The special Data UTXO type has been removed and data functionality has been rolled into the payment UTXO.
 - ValueShuffle: **DiceMix**
 - ValueShuffle: **Composing the super-transaction**. More unit tests are needed. 
 - Networking: **Peer Store**. Based on Kademlia DHT.
 - Networking: **Node Discovery**, including node authentication
 - Networking: Unicast Messaging (*non-simulated*)

The next sprint will be dedicated to thorough testing and bug fixing and will result the launch of the very first Stegos **testnet**!

Tasks for the **Sprint 10** (February, 11th — February, 22th) are:

 - Testing: meticulous testing and bug fixing for transaction processing, block processing, initial randomness (VRFs), consensus, persistence and bootstrap
 - Core: Node CLI enhancements
 - Core: Orphan transactions processing
 - Core: Limiting the maximum size of a block
 - ValueShuffle: **first working implementation**
 - DevOps: Metrics and logs collection and processing (Logstash, Prometheus, Grafana, ElasticSearch, Filebeat, Kibana, etc.)
 - DevOps: **TestNet deployment on AWS**
 
 We are going to freeze merging new features early on in the second week of the Sprint 10, in order to release the testnet binary and launch tesnet nodes on AWS by Thursday, February 21st. So it may happens that ValueShuffle transaction mixer will not be ready by that time and we will release it two weeks later, mid-March.