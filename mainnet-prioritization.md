Prioritization of Mainnet features for the initial release.

- <a href="#must">Must Have</a>
- <a href="#should">Should Have</a>
- <a href="#could">Could Have</a>
- <a href="#wont">Won't Have</a>

## <a name="must"></a>Must Have

Features which are critical for the release. Blocks the release.

| **EPIC** | **WHY IT IS IMPORTANT** | **ESTIMATION**, man/days |
| ---------|-------------------------|--------------------------|
| New group formation algorithm | No sharding means that one group of validators will verify blocks, we have to limit the size of this group | ??? |
| New leader election algorithm | Because of the new group formation algortithm, we probably will need new algorithm for leader elections | ??? |
| Determine realistic epoch length | Short epochs are bad because of reconfiguration takes time, long epoch are bad if only the leader gets rewarded | ??? |
| Incentives for validators | If epoch length is long then we have incentivize validators | ??? |
| Slashing | Having no slashing means irresponsible validators and leaders | ??? |
| Token Distribution | How we can prove in a court that we have sent tokens to investors? | ??? |
| Genesis Generator from CSV | Needed for initial distribution for tokens | ??? |
| ValueShuffle | Flagship feature of the product | ??? |
| Real persistency | Currently blockchain is stored both on disk and in memory. Therefore, we are limited to 8-16GB of blockchain data on the single host | ??? |
| HTTP API / WebSockets | Needed for Wallet GUI. | ??? |
| Wallet GUI | Needed for marketing | ??? |
| Exchange integration | We need to establish the trade of our tokens on crypto-exchanges | ??? | 
| NAT Traversal | Needed for users behind firewalls and NATs | ??? |
| Kademlia DHT-based routing and RaptorQ erasure codes | To make network robust | ??? |
| DDoS protection via PoW-style riddle solving on network connect | Protection against DDoS | ??? |
| Passphrase for secret keys | Needed for security. | ??? |
| Stress Testing | The mainnet must be well-tested | ??? |
| Hard-forking mechanism | We need a way to upgrade the network | ??? |
| External independent code audit | Probably will be required by exchanges | ??? |

Total: xxx man/weeks.

## <a name="should"></a>Should Have

Features which are important for the release but not necessary and don't block the release

| **EPIC** | **WHY IT IS IMPORTANT** | **ESTIMATION**, man/days |
| ---------|-------------------------|--------------------------|


Total: xxx man/weeks.

## <a name="could"></a>Could Have

Feature which are desirable but not necessary and don't block the release. Usually things which can improve user experience or customer satisfaction for little development cost.

Total: 0 man/weeks.

## <a name="wont"></a>Won't have

Features which are excluded from the initial release.

Total: 0 man/weeks.
