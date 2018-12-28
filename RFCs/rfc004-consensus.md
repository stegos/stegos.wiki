Stegos Consensus Algorithm is based on **Practical Byzantine Fault Tolerance (pBFT)** [[1]] protocol in **Tendermint** [[2]] interpretation for for blockchain.


## States

![State Diagram](https://raw.githubusercontent.com/wiki/stegos/stegos/RFCs/tendermint-state-diagram.png)


## Messages

Basic Packet Structure:

```
pub struct ConsensusMessage {
    pub round: u64,
    pub body: ConsensusMessageBody,
    pub pkey: SecurePublicKey,
    pub sig: SecureSignature,
}
```

* Hash(ConsensusMessage) = Hash(round | body)
* Signature(ConsensusMessage) = Signature(Hash(ConsensusMessage), skey) where `skey` is sender's PBC secure secret key.

Payload:

```
pub enum ConsensusMessageBody {
    Propose {
        // A request to sign
        request: Request, // a request to sign

        // A proof needed to sign Request.
        // Used by Validators to check that Request is valid.
        proof: Proof, 

        // For example, for blockchain monetary block:
        // Request = MonetaryBlock,
        // Proof = {
        //   tx_hashes: Vec<Hash>,
        //   fee_output: Option<Output>,
        // }
    },
    PrevoteReject {
        proposal_hash: Hash, // hash of original Propose ConsensusMessage
    },
    PrevoteAccept {
        proposal_hash: Hash, // hash of original Propose ConsensusMessage
    },
    PrecommitReject {
        proposal_hash: Hash, // hash of original Propose ConsensusMessage
    },
    PrecommitAccept {
        proposal_hash: Hash, // hash of original Propose ConsensusMessage
        request_hash: Hash, // hash of proposal.request
        request_hash_sig: SecureSignature, // sign(hash(proposal.request), skey)
    },
}
```
 
[1]: http://pmg.csail.mit.edu/papers/osdi99.pdf
[2]: https://allquantor.at/blockchainbib/pdf/buchman2016tendermint.pdf

