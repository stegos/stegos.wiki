# Unicast delivery protocol.

Delivery module implements `NetworkBehaviour` libp2p trait.
It consisis of 3 layers:

## Wire protocol

Takes raw byte-stream and converts into the stream of Rust structures, using protobuf encoding

## Protocol handler

Protocol handler works over established TCP connection. Upon receiving the message for delivery, it opens substream to the recipient, performs mutual validation and delivers the message. See the diagram for delivery workflow.

![Protocol handler workflow]((https://raw.githubusercontent.com/wiki/stegos/stegos/TechnicalNotes/Network/unicast_handler.jpg))

## NetworkBehaviour

Implements high-level API.

- accepts messages for delivery
- performs establishing of TCP connections\
- when connection is established, passes messages to the protocol handler for actual delivery
