Stegos Consensus Algorithm is based on **Practical Byzantine Fault Tolerance (pBFT)** [[1]] protocol with **Tendermint** [[2]] adapation for blockchain.


## States

![State Diagram](https://raw.githubusercontent.com/wiki/stegos/stegos/RFCs/tendermint-state-diagram.png)


### NewRound

<a name="new_round"></a>

A new round started. No proposal received yet.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - leader's PBC secure public key.
- `validators: Set<SecurePublicKey>` - the list of validators, including leader.

#### Transitions:

* => <a href="propose"><b>Propose State</b></a> on <a href="messages">Propose Message</a> from current leader.
* => ??? on `CONSENSUS_TIMEOUT`.

### Propose State
<a name="propose"></a>

Proposal received and node is validating it.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - leader's PBC secure public key.
- `validators: Set<SecurePublicKey>` - the list of validators, including leader.
- `request: Request` - a request to negotiate
- `proof: Proof` - a proof needed to validate Request
- `proposal_hash` - a hash of `Proposal` message.
- `prevote_accepts`: Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `prevote_rejects`: Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.
- `precommit_accepts`: Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `precommit_rejects`: Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.

#### Transitions:

* => <a href="prevote_accept"><b>PrevoteAccept State</b></a> if node accepts `Request`.
* => <a href="prevote_reject"><b>PrevoteReject State</b></a> if node rejects `Request`.

Node must finish validation before `deadline`



### Prevote_Accept

### Prevote_Reject

### Precommit_Accept

### Precommit_Reject

### Commit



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

<a name="messages"></a>
```
pub enum ConsensusMessageBody {
    Propose {
        // A request to sign
        request: Request, // a request to sign

        // A proof needed to validate Request.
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

