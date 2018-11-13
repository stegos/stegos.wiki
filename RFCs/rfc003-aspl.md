# Active Staked Participants List (ASPL) formation

Internal ASPL will be managed by means of `HeartbeatService`

`HeartbeatService` consists of single pair `Future` implementing the protocol and any nuber of `Handler`, used by upstream code to subscribe to the ASPL updates.

This pair is created by calling `.new_heartbeat_service(node_public_key: Vec<u8>>)` method on the `Node` object.

Returned `Future` must be run to completion via Tokio Runtime.
`Handler` has `.subscribe()` method, which will return `mpsc::unbounded<>` channel, which will stream update events for ASPL
