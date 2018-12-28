Stegos Consensus Algorithm is based on **Practical Byzantine Fault Tolerance (pBFT)** [[1]] protocol with **Tendermint** [[2]] adapation for blockchain.

**Table of contents**:

1. <a href="#states">STATES</a>

* <a href="#wait_proposal">WAIT_PROPOSAL</a>
* <a href="#wait_prevote">WAIT_PREVOTE</a>
* <a href="#wait_precommit">WAIT_PRECOMMIT</a>
* <a href="#wait_commit">WAIT_COMMIT</a>

2. <a href="#messages">MESSAGES</a>

3. <a href="#todo">TODO</a>

## STATES

<a name="states"></a>

TODO: draw a new state diagram.

### WAIT_PROPOSAL

<a name="wait_proposal"></a>

* A new round has started. 
* No `Proposal` received yet. 
* `Node` is waiting for a proposal signed by `Leader`.
* `Leader` is forming `Proposal` and sends it to the network.
* `Node` moves to <a href="#wait_precommit"><b>WAIT_PREVOTE</b></a> when a signed `Proposal` is received from the current `Leader`.
* `Node` sends `PrevoteReject` message and moves to <a href="#wait_precommit"><b>WAIT_PREVOTE</b></a> on `deadline`.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - leader's PBC secure public key.
- `validators: Set<SecurePublicKey>` - the list of validators, including leader.

### WAIT_PREVOTE
<a name="wait_prevote"></a>

* If `Proposal` has been received then node validates `Proposal` and sends either `PrevoteAccept` or `PrevoteReject` before `deadline`. Node `PANICS` if it can't finish validation before `deadline`.
* Node collects all valid `Prevote` and `Precommit` messages for this round.
* Node sends `PrecommitAccept` and moves to <a href="#wait_precommit"><b>WAIT_PRECOMMIT</b></a> if it has accepted proposal and 2/3 of `PrevoteAccept` messages have been collected.
* Node sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>WAIT_PRECOMMIT</b></a> if it has rejected accepted but 2/3 of PrevoteReject have been collected. **[???]**
* Node sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>WAIT_PRECOMMIT</b></a> if it has rejected proposal and 2/3 of PrevoteReject messages have been collected. **[???]**
* Node sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>WAIT_PRECOMMIT</b></a> if it has rejected proposal but 2/3 of `PrevoteAccept` have been collected.
* Node sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>WAIT_PRECOMMIT</b></a> on `deadline`.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - `Leader's` PBC secure public key.
- `validators: Set<SecurePublicKey>` - the list of validators, including `Leader`.
- `request: Request` - a request to negotiate
- `proof: Proof` - a proof needed to validate Request
- `proposal_hash` - a hash of `Proposal` message.
- `prevote_accepts`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `prevote_rejects`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.
- `precommit_accepts`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `precommit_rejects`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.

### WAIT_PRECOMMIT
<a name="wait_precommit"></a>

* `Node` collects all valid `Precommit` messages for this round.
* `Node` does not accept `Prevote` messages anymore.
* `Node` moves to <a href="#wait_commit"><b>WAIT_COMMIT</b></a> if 2/3 of `PrecommitAccept` votes have been collected (`Node's` own vote doesn't matter).
* `Node` moves to <a href="#wait_proposal"><b>WAIT_PROPOSAL"</b></a> if 2/3 of `PrecommitReject` votes have been collected (`Node's` own vote doesn't matter).
* `Node` accepts `SealedBlock` if it has 2/3 of votes (own vote doesn't matter) and moves to <a href="#wait_proposal"><b>WAIT_PROPOSAL</b></a>.

*TODO: timeout and locks*

### WAIT_COMMIT
<a name="wait_precommit"></a>
 
* `Leader` creates multisignature, sends `SealedBlock` and moves to <a href="#wait_proposal"><b>WAIT_PROPOSAL</b></a> if 2/3 of `PrecommitAccept` votes have been collected and these 2/3 include `Leader's` `PrecommitAccept`. **[???]**
* `Node` accepts `SealedBlock` if it has 2/3 of votes (own vote doesn't matter) and moves to <a href="#wait_proposal"><b>WAIT_PROPOSAL</b></a>.
* `Node` plays `Leader's` role on `deadline` (only if this node `PreVoted` and `Precommited` to this block). **[???]**

## MESSAGES

<a name="messages"></a>

![Messages](https://raw.githubusercontent.com/wiki/stegos/stegos/RFCs/tendermint-state-diagram.png)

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
