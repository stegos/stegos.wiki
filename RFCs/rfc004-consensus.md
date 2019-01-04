Stegos Consensus Algorithm is based on **Practical Byzantine Fault Tolerance (pBFT)** [[1]].

Unlike **Tendermint** [[2]], this protocol doesn't implement idea of rotating leaders and locks.
The same leader is used for all rounds in epoch. The number of rounds and/or `SealedBlocks` is limited to some reasonable value. In case of leader failure or when +2/3 supermajority is lost, the protocol itself <a href="#failure">blocks completely</a>. A new `ValidatorGroup` with a new leader is created in this case.

**Table of contents**:

1. <a href="#states">STATES</a>

* <a href="#wait_proposal">PROPOSE</a>
* <a href="#wait_prevote">PREVOTE</a>
* <a href="#wait_precommit">PRECOMMIT</a>
* <a href="#wait_commit">COMMIT</a>
* <a href="#failure">FAILURE</a>

2. <a href="#messages">MESSAGES</a>

3. <a href="#todo">TODO</a>

## STATES

<a name="states"></a>

At any stage `Node` must accept `SealedBlock` if it has +2/3 of votes. 
In this case all collected voted must be discarded, `round` value increases by one and state changed to `PROPOSE`.

### PROPOSE

<a name="wait_proposal"></a>

* A new round has started. 
* No `Proposal` received yet. 
* `Node` is waiting for a proposal signed by `Leader`.
* `Leader` is forming `Proposal` and sends it to the network.
* `Node` moves to <a href="#wait_precommit"><b>PREVOTE</b></a> when a signed `Proposal` is received from the current `Leader`.
* `Node` sends `PrevoteReject` message and moves to <a href="#wait_precommit"><b>PREVOTE</b></a> on `deadline`.

**TODO**: `PrevoteReject` includes `request_hash = Hash(Request)`. How to send `PrevoteReject` without having a proposal? 

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - leader's PBC secure public key.
- `validators: Map<SecurePublicKey, i64>` - the list of validators with stakes, including leader.

### PREVOTE
<a name="wait_prevote"></a>

* If `Proposal` has been received then node validates `Proposal` and sends either `PrevoteAccept` or `PrevoteReject` before `deadline`. Node `PANICS` if it can't finish validation before `deadline`.
* `Node` collects all valid `Prevote` and `Precommit` messages for this round.
* `Node` sends `PrecommitAccept` and moves to <a href="#wait_precommit"><b>PRECOMMIT</b></a> if it has accepted proposal and 2/3 of `PrevoteAccept` messages have been collected.
* `Node` sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>PRECOMMIT</b></a> if it has accepted proposal but 2/3 of `PrevoteReject` have been collected. 
* `Node` sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>PRECOMMIT</b></a> if it has rejected proposal and 2/3 of `PrevoteReject` messages have been collected. 
* `Node` sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>PRECOMMIT</b></a> if it has rejected proposal but 2/3 of `PrevoteAccept` have been collected.
* `Node` sends `PrecommitReject` and moves to <a href="#wait_precommit"><b>PRECOMMIT</b></a> on `deadline`.
* `Node` accepts `SealedBlock` if it has 2/3 of votes (own vote doesn't matter), increases `round` value and moves to <a href="#wait_proposal"><b>PROPOSE</b></a>.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - `Leader's` PBC secure public key.
- `validators: Map<SecurePublicKey, i64>` - the list of validators with stakes, including leader.
- `request: Request` - a request to negotiate
- `proof: Proof` - a proof needed to validate Request
- `prevote_accepts`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `prevote_rejects`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.
- `precommit_accepts`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteAccept votes.
- `precommit_rejects`: `Map<SecurePublicKey, SecureSignature>` - the set of PrevoteReject votes.

### PRECOMMIT
<a name="wait_precommit"></a>

* `Node` collects all valid `Precommit` messages for this round.
* `Node` does not accept `Prevote` messages anymore.
* `Node` moves to <a href="#wait_commit"><b>COMMIT</b></a> if 2/3 of `PrecommitAccept` votes have been collected (`Node's` own vote doesn't matter).
* `Node` increases `round` value and moves to <a href="#wait_proposal"><b>PROPOSE"</b></a> if 2/3 of `PrecommitReject` votes have been collected (`Node's` own vote doesn't matter).
* `Node` accepts `SealedBlock` if it has 2/3 of votes (`Node's` own vote doesn't matter), increases `round` value and moves to <a href="#wait_proposal"><b>PROPOSE</b></a>.
* `Node` moves to <a href="#failure"><b>FAILURE</b></a> on `deadline`.

### COMMIT
<a name="wait_precommit"></a>
 
* `Leader` creates multisignature, sends `SealedBlock` and moves to <a href="#wait_proposal"><b>PROPOSE</b></a> if 2/3 of `PrecommitAccept` votes have been collected and these 2/3 include `Leader's` `PrecommitAccept`.
* `Node` accepts `SealedBlock` if it has 2/3 of votes (own vote doesn't matter) and moves to <a href="#wait_proposal"><b>PROPOSE</b></a>.
* `Node` seals the block and sends it to the network on `deadline` (only if this node `PreVoted` and `Precommited` to this block). 
* `Node` moves to <a href="#failure"><b>FAILURE</b></a> on `deadline`.

### FAILURE
<a name="failure"></a>

Unrecoverable state. `Node` waits until consensus is restarted by external arbiter.
Negotiated `Request` may be discarded by the new validator group.

## MESSAGES

<a name="messages"></a>

![Messages](https://raw.githubusercontent.com/wiki/stegos/stegos/RFCs/tendermint-state-diagram.png)

Basic Packet Structure:

```
pub struct ConsensusMessage {
    pub round: u64,
    /// Message Body.
    pub body: ConsensusMessageBody<Request, Proof>,
    /// Secure Public Key used to sign this message.
    pub pkey: SecurePublicKey,
    /// Secure Signature.
    pub sig: SecureSignature,
}
```

* Hash(ConsensusMessage) = Hash(round | body)
* Signature(ConsensusMessage) = Signature(Hash(ConsensusMessage), skey) where `skey` is sender's PBC secure secret key.

Payload:

<a name="messages"></a>
```
pub enum ConsensusMessageBody<Request, Proof> {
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
        request_hash: Hash,
    },
    PrevoteAccept {
        request_hash: Hash,
    },
    PrecommitReject {
        request_hash: Hash,
    },
    PrecommitAccept {
        request_hash: Hash,
        request_hash_sig: SecureSignature,
    },
}
```
 
[1]: http://pmg.csail.mit.edu/papers/osdi99.pdf
[2]: https://allquantor.at/blockchainbib/pdf/buchman2016tendermint.pdf
