When nodes need to make some decision about random they can use VRF tickets mechanism, which is described in https://eprint.iacr.org/2017/406.pdf (IV.A).

We use modification of that algorithm, to describe it, we can split them into 5 phases:

## Detecting that consensus stops

Each time node receive new valid block, it should synchronize his "time", and start a timer, that will detect network malfunction.
When nodes understand that no new block was produced by consensus for some time `T`, nodes starting VRF tickets mechanism.

## Ticket propagation

1. Node calulates `ticket = VRF(HASH_OF_PREVIOUS_BLOCK || V)`, where V is a "viewchange" counter that starts from 0, and increase every time VRF ticket fails to reach consensus on new group majority;
2. node broadcast ticket to each other nodes;
3. on timeout \Delta, node stop to receive new ticket, node validate ticket from all nodes and collect them into array TICKETS;

## Calculating winner

1. node sort array TICKETS, and take LOWEST hash value;
2. then node run [group formation](https://github.com/stegos/stegos/wiki/validators-group) algorithm with this hash as random seed value;
3. by result of this algorithm node understand new "candidates" of consensus group, if node detected that it's public key are part of "consensus group", node start [consensus state machine](https://github.com/stegos/stegos/wiki/rfc004-consensus).

## Checking that everyone on the same page
When node detect that it's a new leader "candidate", it should broadcast a new KeyBlock, and start CoSi on it.
Valid nodes should participate in consensus, if they found that ticket, that was provided in KeyBlock is valid, and contain hash value lower or equal with hash value that they receive by itself.

If by result of VRF tickets mechanism, different nodes decide about different group "candidates", the network should choose between them, by using "fork resolution mechanism".

If by result of VRF tickets mechanism, no one produce new KeyBlock for time `T` then node start new round of VRF tickets mechanism, it should increase `viewchange` counter `V` and start [Ticket propagation](https://github.com/stegos/stegos/wiki/RFC004-VRF-tickets-for-random.#ticket-propagation)