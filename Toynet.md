# Livepeer Toy Network

The Livepeer Toy Network (toynet) consists of a limited number of bootnodes running on AWS and some default settings so that it is easy to get up and running and test out Livepeer while connecting to other peers.

*Disclaimer: Livepeer is pre-release alpha software which will be updated very frequently. The code running on the  nodes on the toynet is likely to change, and could result in your local node not functioning properly along with the rest of the network. A more stable test network will be created in a subsequent release milestone.*

## Connecting to the toynet

By default, a fresh build of `livepeer` should connect to the toynet automatically. Simply run:

`livepeer`

The terminal will output `adding new peer: ...` as it discovers peers, and at the minimum it should discover the bootnodes.

## Default settings

The following settings are default, and don't need to be provided or changed. However they are provided for documentation in case you are running your own local network and would like to change them.

### Network ID

The toynet network id `326326`. This is the default, but can also be passed via the `--lpnetworkid` flag to livepeer as such:

`livepeer --lpnetworkid 326326`

To run your own local test network, just change this value.

### Bootnodes

The current bootnodes that are hardcoded can always be found in `/cmd/livepeer/main.go` in the `toynetBootnodes` variable. Check there for the actual nodes your node will try to connect to. The initial values for this were:

  `"enode://fb4c232eb8ed424d513b3a9df229fe003629420f62041381ff5b560c0b69ad4e4c977cc475391295217a7e4b324d8303922989aa699956201f79412ec38247f0@52.14.103.190:30399",		"enode://5639b23de156e605eac5e169a44917767d3776f938a96bbdd0e26ef40235bc23b9c219d55ec3bbe84b4461659142e2f991fd994847ecb5179ca2c53db864ec0e@52.14.16.38:30399"`

If, for whatever reason, your node is not connecting to these automatically, you can execute an `addPeer` command via geth in a new terminal window:

`geth --exec "admin.addPeer(\"enode://fb4c232eb8ed424d513b3a9df229fe003629420f62041381ff5b560c0b69ad4e4c977cc475391295217a7e4b324d8303922989aa699956201f79412ec38247f0@52.14.103.190:30399\")" attach ./40/livepeernet/bzzd.ipc`

Your --datadir in this example is `./40/`. The default, depending on platform, may be `~/.ethereum`.

## Visualization

The toynet also hosts a visualization server at 

[http://gateway1-toynet.livepeer.org:8585/](http://gateway1-toynet.livepeer.org:8585/)

Nodes do not report their activity by default to this central server, but if you start livepeer with the `--viz --vizhost http://gateway1-toynet.livepeer.org:8585` options, then your node will report actions to this server.

Pass the `?streamid=<your stream id>` url parameters and view who is broadcasting, consuming, and relaying your stream.