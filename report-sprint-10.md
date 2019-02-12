# Tech report, 2019-02-11

During past two weeks our development team has been working hard in order to finalize all major features of upcoming testnet release.

The following tasks were done in **Sprint 9** (January, 29th — February, 8th):

 - Core: **Blockchain persistency**, now blocks are stored on disk, currenty without pruning
 - Core: **Node bootstrap**, a new node can connect to arbitrary Stegos nodes and download all neccessary blocks
 - Core: A dedicated Data UTXO type has been removed and data-bearing UTXOs made unintelligible from payment UTXOs
 - ValueShuffle: **DiceMix**
 - ValueShuffle: **Super-transaction formation** (though needs some more unit tests) 
 - Networking: **Peer Store**, based on Kademlia DHT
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