# Milestones

The Livepeer project is very early, and as such, the full scope of
what needs to be accomplished is still being designed. For now, these
are the major release milestones for the project.

| Milestone | Description | Target Date |
|-----------|-------------|-------------|
| **Proof of concept** | Create a P2P network in which video can be broadcast, consumed, and propagated along at scale. Launch a toynet. | Q1 2017 |
| **Alpha** | Protocol is designed, and incentives are implemented within the network. LPMS supports adaptive bitrate streaming with RTMP in and HLS out. Launch a testnet. | Q3 2017 | 
| **Beta** | LPMS supports majority of functionality to support common live streaming use cases and prepare streams to reach every device. Initial token is distributed. Bounties on testnet are complete and protocol is vetted. Governance structures are in place. Go to main net. | |
| **1.0** | Production ready protocol, incentives, LPMS, and user facing client software to bring Livepeer as a solution to end users (existing broadcasters). | |
| **2.0** | Extensibility release. Livepeer as a platform. Architecture for protocol extensions in both the LPMS to add additional features and custom filters to video processing, as well as extensions at the ecosystem level, where other Ethereum based services can tap into the Livepeer network at the smart contract interaction level. | |

## Project Specific Roadmaps

### Livepeer Protocol
- [x] Whitepaper
- [ ] Livepeer Smart Contracts
  - [ ] LPT
  - [ ] Deposits, Bonding, Delegation
  - [ ] Transcoding Rounds
  - [ ] Reward
  - [ ] Slashing Conditions
  - [ ] Verification
  - [ ] Governance
- [ ] Verification / Truebit
  - [ ] ~Lanai based transcoding (Possibly moving to new architecture)~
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
  - [ ] Adaptive bitrate support over HLS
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
- [ ] Extensibility
  - [ ] Frame by frame processing and computation

### Livepeer Token

- [ ] Smart contract implementation
- [ ] Testnet deployment (TestLPT)
- [ ] Peer review
- [ ] Bug bounty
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
  - [ ] Transcoding management daemon
- [ ] Toynet
  - [x] Bootnodes deployed
  - [x] Visualization server deployed
  - [x] p2p network forms and propagates messages and videos
  - [ ] Basic transcoding operations and multiple outputs per input
  - [x] Any node can broadcast video and any node can request/consume video
- [ ] Testnet
  - [ ] Protocol token in use and exchanged for content distribution
  - [ ] Incentives for transcoding
  - [ ] Transcoder role filled via delegation
  - [ ] Experimental market based pricing for transcoding
- [ ] Mainnet...

### Client

As infrastructure, Livepeer is focused more on the protocol layer than the client/application layer. Still, it would be useful to the ecosystem if users had an easy to use client to test out sending and consuming a live stream without having to drop down into the protocol level details. This section outlines sample client goals for this purpose.

- [ ] Electron client
  - [ ] Broadcast via web cam
  - [ ] Consume via in app web player
- [ ] Web based client
  - [ ] Livepeer.js client library for web interoperability with a local Livepeer node.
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



