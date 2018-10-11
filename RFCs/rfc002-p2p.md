# Direct peer-to-peer communications

## Preface

The communication model is mostly taken from [Grin project](https://github.com/mimblewimble/grin). The main difference is that each connection consists of at least 2 substreams:

* Broadcasting (floodsub)
* Network control substream

Here is higher-level description of control protocol.

## Bootstrap

* When new node started, it tries to connect to preconfigured set of "bootstrap" nodes.

* When new outgoing connection is established, node sends request for all known peers.

* "Seed" loop started

## "Seed" loop

* Every N (20 for Grin) seconds the node checks count of currently connected peers. If count is less then M (8 for Grin), then:
  * node sends request for all known peers to all connected nodes
  * initiates connections to known not-connected peers for upto K (25 for Grin) total connected peers

* Every L (10 for Grin) seconds send pings to all connected peers.

* Run cleanup on all known peers (dropping disconnected and silent peers, etc.)

## Additional details

* Peer lists are received asynchronously and stored in PeerStore, which is periodically persisted for use after node restart

* Following `rust-libp2p` design, we are going to use `protobuf` for on-wire encoding.
