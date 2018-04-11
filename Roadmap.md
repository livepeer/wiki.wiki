# Milestones

The Livepeer project is very early, and as such, the full scope of
what needs to be accomplished is still being designed. You can [read about the philosophical phases of the Livepeer roadmap here](https://medium.com/livepeer-blog/livepeer-network-phases-b196ab42264b).

| Milestone | Description | Target Date |
|-----------|-------------|-------------|
| **Proof of concept** | Create a P2P network in which video can be broadcast, consumed, and propagated along at scale. Launch a toynet. | Q1 2017 |
| **Snowmelt (Alpha)**  | Protocol is designed, and incentives are implemented within the network. LPMS supports adaptive bitrate streaming with RTMP in and HLS out. Launch a testnet. | Q3 2017 | 
| **Tributary (Beta)** | LPMS supports majority of functionality to support common live streaming use cases and prepare streams to reach every device. Initial token is distributed. Bounties on testnet are complete and protocol is vetted. Governance structures are in place. Go to main net. | |
| **Streamflow** | Performance release focusing on peer-to-peer video distribution, WebRTC support to bridge Livepeer into the browser, seeding incentives, and more codecs. | |
| **Confluence** | Production ready user facing release. Clients for major platforms, privacy and rights managements solutions. Move beyond just developers to traditional broadcasters. | |
| **Delta** | Full decentralization. Move beyond somewhat trusted verification solutions to Truebit. | | 
| **Ocean** | Extensibility release. Livepeer as a platform. Architecture for protocol extensions in both the LPMS to add additional features and custom filters to video processing, as well as extensions at the ecosystem level, where other Ethereum based services can tap into the Livepeer network at the smart contract interaction level. | |

## Project Specific Roadmaps

### Livepeer Protocol
- [x] Whitepaper
- [x] Livepeer Smart Contracts
  - [x] LPT
  - [x] Deposits, Bonding, Delegation
  - [x] Transcoding Rounds
  - [x] Reward
  - [x] Slashing Conditions
  - [x] Verification
  - [ ] Governance
- [ ] Verification / Truebit
  - [x] Livepeer verifier
  - [x] Oraclize verifier
  - [ ] ~Lanai based transcoding (Possibly moving to new architecture)~
  - [ ] WASM transcoding for the Truebit VM
  - [ ] Custom verification game?
  - [ ] Livepeer/Truebit interface
- [ ] Video Distribution Protocol
  - [ ] Spec
  - [x] Baseline (push-based) delivery
  - [ ] PPSPP
  - [ ] Tit-for-tat bandwidth accounting

### Livepeer Media Server

- [ ] Input Sources
  - [x] Input over RTMP
- [ ] Output Formats
  - [x] Output over RTMP
  - [x] Output over FLV
  - [x] Output over HLS
  - [ ] Output over MPEG-DASH
  - [x] Adaptive bitrate support over HLS
- [x] Transrating
- [ ] AVC Codec Support
  - [x] H264
  - [ ] VP8
  - [ ] VP9
  - [ ] ...
- [ ] SVC Codec Support
- [ ] Audio
  - [x] AAC
  - [ ] MP3
  - [ ] TBD audio formats
- [ ] Other features
  - [ ] Thumbnail generation
  - [ ] Closed captioning
  - [ ] Stream caching / playback
  - [ ] DVR
  - [ ] Stream splicing
  - [ ] Advertising support
  - [ ] Analytics
  - [ ] Timing metadata
  - [ ] Image Overlay
- [ ] Extensibility
  - [ ] Frame by frame processing and computation

### Livepeer Token

- [x] Smart contract implementation
- [x] Testnet deployment (TestLPT)
- [x] Peer review
- [x] Bug bounty
- [x] Audit
- [ ] Crowd distribution
- [ ] Main net deployment

### Livepeer Network

- [ ] Nodes
  - [x] Golang node implementation
  - [ ] OS X light client implementation (SDK)
    - [ ] Embedding Livepeer video into an iOS app
    - [ ] Broadcast from iOS app
  - [ ] Javascript node implementation
  - [ ] Android light client implementation
    - [ ] Embedding Livepeer video into an Android app
    - [ ] Broadcast from Android app
  - [x] Transcoding management daemon
- [x] Toynet
  - [x] Bootnodes deployed
  - [x] Visualization server deployed
  - [x] p2p network forms and propagates messages and videos
  - [x] Basic transcoding operations and multiple outputs per input
  - [x] Any node can broadcast video and any node can request/consume video
- [x] Testnet
  - [x] Protocol token in use and exchanged for transcoding
  - [x] Incentives for transcoding
  - [x] Transcoder role filled via delegation
  - [x] Experimental market based pricing for transcoding
- [ ] Mainnet...

### Client

As infrastructure, Livepeer is focused more on the protocol layer than the client/application layer. Still, it would be useful to the ecosystem if users had an easy to use client to test out sending and consuming a live stream without having to drop down into the protocol level details. This section outlines sample client goals for this purpose.

- [x] Electron client
  - [x] Broadcast via web cam
  - [x] Consume via in app web player
- [ ] Web based client
  - [x] Livepeer.js client library for web interoperability with a local Livepeer node.
  - [ ] Delegation interface.
- [ ] iOS client
  - [ ] Broadcast via iOS app
  - [ ] Share out link to consume via web or mobile browser
  - [ ] Bonus points if it deeplinks into the app to consume natively
- [ ] Android client
  - [ ] Broadcast via Android app
  - [ ] Share out link to consume via web or mobile browser
  - [ ] Bonus points if it deeplinks into the app to consume natively
- [ ] Desktop client
  - [ ] OBS-style, pro, broadcasting dashboard that runs natively on desktop (TBD)



