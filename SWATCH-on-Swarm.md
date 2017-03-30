# SWATCH on Swarm

The [Livepeer node](http://github.com/livepeer/go-livepeer) is built on top of Ethereum and [Swarm](http://swarm-gateways.net), which provides the DEVp2p networking layer to manage peer discovery and connections, as well as persistent content addressed storage in a decentralized way. The Swarm project has an item on their roadmap called SWATCH, which stands for "Streaming With Adaptive Transmission Channels", which essentially aims to allow live video and audio streams to be passed through the underlying Swarm peer network. This high level overview of the goals for SWATCH can be found in [this gist](https://gist.github.com/zelig/74b3486bcd5523a0b61e12d804d3c00d).

While Livepeer's media server, node, and network facilitate transcoding and interfaces for providing and requesting live video, if Swarm can handle the underlying transport of the streams themselves through the peer network, this is a bonus. This page is a work in progress outline that attempts to define how to formalize SWATCH within Swarm.

## Goals

1. Add stream support to Swarm so that realtime data can be published and consumed through the Swarm network.
2. Add persistence options - record the stream into Swarm.
3. Support adaptive bitrate streaming. *See [questions](open-questions) below as to whether this is necessary*

## SWATCH Protocol

The core unit within SWATCH is **the stream**. A stream can be provided by an origin node, and users who subscribe to the stream will have the data routed to them through the network in near real time, until they unsubscribe from the stream.

The three messages that need to be added to the Swarm protocol, or introduced as a SWATCH subprotocol are:

`subscribeToStream(streamID)`   
`unsubscribeFromStream(streamID)`   
`streamData(streamID, streamDataPacket)`

Upon `subscribeToStream()`, messages containing packets of stream data will be pushed from the origin node through the network to your node within `streamData()` messages. The `unsubscribeFromStream()` message is necessary to alert upstream peers in this routing configuration to stop pushing data to your node.

### StreamID

A `streamID` contains two portions:

1. the nodeID of the origin node that is publishing the stream.
2. a unique identifier for this stream itself, in the case that the origin can be publishing many streams.

This can either take the form of a node address appended to a random stream id, such as:

`streamID = 775e0db8433c5b49fb7cfc8eb639c0a221cb074b187eca8103122bf736c64801ca5aab91001153bf9f44e3788b714f2f0253d46c3b985891ff1400899f3af767`

Or it can take the form of a multi part path such as:

`bzz://stream/775e0db8433c5b49fb7cfc8eb639c0a221cb074b187eca8103122bf736c64801/id/ca5aab91001153bf9f44e3788b714f2f0253d46c3b985891ff1400899f3af767`

It is not necessary that the unique identifier portion be in the same address space as the node address, but it is necessary that the node address be part of the id so that requests will route towards the origin node.

Since the decentralized network needs to know how to route a `subscribeToStream()` request towards the origin node, either all the way, or until an intermediate node already can provide the stream, it's necessary that the streamID.

### Constructing the peer overlay network

TBD

### Managing upstream and downstream connections 

TBD

## Open Questions 

1. Some of the original ideas for SWATCH seem to include adaptive bitrate streaming handled natively. This would require multiple renditions of the stream made available as part of the manifest. It would also require the origin node to be able to provide multiple streams into Swarm, and thus, a media server capable of performing the transcoding/transrating/transmuxing necessary to format these streams for input into the network. While stream support within Swarm seems like a natural fit for moving realtime data through the network with optional persistence, the media server and adaptive bitrate streaming portion seems to fall further afield of the scope of Swarm. 

2. What's the ideal network overlay on top of the existing Swarm Kademlia to support realtime streaming of video? One concept is the multicast tree as described in the SWATCH gist linked above. It's questionable how well this can survive high churn in a realtime environment. Other options include more well connected peer overlays which introduce some redundancy and waste in exchange for resilience in a live setting. This will be an ongoing research area.

