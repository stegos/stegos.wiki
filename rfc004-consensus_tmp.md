Stegos Consensus Algorithm is based on **Practical Byzantine Fault Tolerance (pBFT)** [[1]] protocol with **Tendermint** [[2]] adapation for blockchain.

**Table of contents**:

1. <a href="#states">STATES</a>

* <a href="#new_round">NEW_ROUND</a>
* <a href="#propose">PROPOSE</a>
* <a href="#prevote_accept">PREVOTE_ACCEPT</a>
* <a href="#prevote_reject">PREVOTE_REJECT</a>
* <a href="#precommit_accept">PRECOMMIT_ACCEPT</a>
* <a href="#precommit_reject">PRECOMMIT_REJECT</a>
* <a href="#commit">COMMIT</a>

2. <a href="#messages">MESSAGES</a>

3. <a href="#todo">TODO</a>

## STATES

<a name="states"></a>

![State Diagram](https://raw.githubusercontent.com/wiki/stegos/stegos/RFCs/tendermint-state-diagram.png)

This protocol modeled as a replicated state machine. Every state transition MUST produce a new network message.

### NEW_ROUND

<a name="new_round"></a>

* A new round has started. 
* No proposal received yet. 
* Node is waiting for a proposal signed by `leader`.
* Leader is forming Proposal and sends it to the network.

#### State

- `round: u64` - round ID.
- `deadline: Instant` - deadline when state must be changed.
- `leader: SecurePublicKey` - leader's PBC secure public key.
- `validators: Set<SecurePublicKey>` - the list of validators, including leader.

#### Transitions:

* => <a href="#propose"><b>PROPOSE</b></a> on <a href="#messages"><b>Propose Message</b></a> from current leader.
* => <a href="#prevote_reject"><b>PREVOTE_REJECT</b></a> on `deadline`.

### PROPOSE
<a name="propose"></a>

* A proposal has been received.
* Node is validating the proposal. 
* Node must finish validation before `deadline`.
* Node collects all valid Prevote and Precommit messages with the same `round` and `proposal_hash`.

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

* => <a href="#prevote_accept"><b>PREVOTE_ACCEPT</b></a> if node accepts `Request`.
* => <a href="#prevote_reject"><b>PREVOTE_REJECT</b></a> if node rejects `Request`.
* => **PANIC** on `deadline`. `deadline` must never occur because node must finish validation before `deadline`. Otherwise either node's performance is not enough or `CONSENSUS_TIMEOUT` is unrealistic. Nothing except **PANIC** can be done in both cases.

### PREVOTE_ACCEPT
<a name="prevote_accept"></a>

* A proposal has been received.
* Node accepted this proposal.
* Node is waiting for 2/3 of PrevoteAccept or PrevoteReject messages.
* All valid Prevote and Precommit messages of this round must be accepted and queued to `prevote_accepts`/`prevote_rejects`/`precommit_rejects`/`precommit_rejects` arrays.

#### State

The same as for <a href="#propose"><b>PROPOSE</b></a>

### Transitions

* => <a href="#precommit_accept"><b>PRECOMMIT_ACCEPT</b></a> if `prevote_accepts` has 2/3+ votes.
* => <a href="#precommit_reject"><b>PRECOMMIT_REJECT</b></a> if `precommit_reject` has 2/3+ vote.
* => <a href="#precommit_reject"><b>PRECOMMIT_REJECT</b></a> on `deadline`.

### PREVOTE_REJECT
<a name="prevote_reject"></a>

* A proposal has been received and node rejected this proposal OR proposal has not been received on time.
* Node is waiting for 2/3 of PrevoteAccept or PrevoteReject messages.
* All valid Prevote and Precommit messages of this round must be accepted and queued to `prevote_accepts`/`prevote_rejects`/`precommit_rejects`/`precommit_rejects` arrays.

#### State

The same as for <a href="#propose"><b>PROPOSE</b></a>

#### Transitions

* => TODO??? <a href="#precommit_reject"><b>PRECOMMIT_REJECT</b></a> if `prevote_accepts` has 2/3+ votes.
* => <a href="#precommit_reject"><b>PRECOMMIT_REJECT</b></a> if `prevote_reject` has 2/3+ vote.
* => <a href="#precommit_reject"><b>PRECOMMIT_REJECT</b></a> on `deadline`.

### PRECOMMIT_ACCEPT

* A proposal has been received.
* Node pre-voted for this proposal.
* 2/3+ of other nodes prevote for this proposal.
* Node is waiting for 2/3 of PrecommitAccept or PrecommitReject messages.
* All valid Precommit messages of this round must be accepted and queued to `precommit_rejects`/`precommit_rejects` arrays. Prevote messages don't matter anymore and can be ignored.

#### State

The same as for <a href="#propose"><b>PROPOSE</b></a>

#### Transitions

* => <a href="#commit"><b>COMMIT</b></a> if `precommit_accepts` has 2/3+ votes.
* => TODO??? **PANIC** if `precommit_rejects` has 2/3+ votes. Network has been forked in this case. It only can happen when more than 1/3 of nodes are Byzantine.
* => TODO??? on `deadline`.

### PRECOMMIT_REJECT
<a name="precommit_reject"></a>

### Transitions

* => <a href="#commit"><b>NEW_ROUND</b></a> if `precommit_rejects` has 2/3+ votes.
* => TODO??? <a href="#commit"><b>WAIT_COMMIT</b> if `precommit_accepts` has 2/3+ votes.
* => TODO??? on `deadline`.

## COMMIT

<a name="commit"></a>

* Node is waiting for a sealed block send by leader.
* Leader collects `request_hash_sig` from all Precommit_Accept messages and form a multi-signature.
* Leader adds multi-signature to the block.
* Leader applies the sealed block to local blockchain.  
* Leader broadcasts the sealed block to ALL nodes including non-validators using some special topic.

## WAIT_COMMIT

* A special state for nodes which are rejected proposal.
* Nodes which are rejected proposal must wait undefined until sealed block is received.
* These nodes must not participate in consensus until sealed block is recevied.

#### State

The same as for <a href="#propose"><b>PROPOSE</b></a>

#### Transitions

* => <a href="#commit"><b>NEW_ROUND</b></a> if sealed block is received on time.
* If block is not received before `deadline` when every validator:
  - Forms multi-signature using Precommit_Accept messages.
  - Applies this block to local blockchain copy.
  - Broadcasts this block to all nodes, including non-validators.
  - Moves to <a href="#commit"><b>NEW_ROUND</b></a> state.

## MESSAGES

<a name="messages"></a>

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


## TODO

<a name="todo"></a>

1. Node can transfer from <a href="#new_round"><b>NEW_ROUND</b></a> to <a href="#prevote_reject"><b>PREVOTE_REJECT</b></a> state if proposal has not been received before `deadline`. Our `PrevoteReject` message contains `proposal_hash` which can't be calculated without having a proposal. (remove `proposal_hash` from requests`).
2. What to do if node is in <a href="#new_round"><b>PREVOTE_REJECT</b></a> state, but 2/3+ pre-voted to accept proposal? (move to PREVOTE_REJECT anyway).
3. What to do if node is in <a href="#new_round"><b>PRECOMMIT_ACCEPT</b></a> state, but 2/3+ pre-commited to reject the proposal? (PANIC!)
4. If sealed block is not received before `deadline` in `COMMIT` phase when every validator node forms multi-sign (can be different of different nodes), seal the block, applies this block to local blockchain copy and broadcast block to the network.
 