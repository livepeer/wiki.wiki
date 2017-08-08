# Livepeer Toy Network

The Livepeer Toy Network (toynet) consists of a limited number of bootnodes running on AWS and some default settings so that it is easy to get up and running and test out Livepeer while connecting to other peers.

*Disclaimer: Livepeer is pre-release alpha software which will be updated very frequently. The code running on the  nodes on the toynet is likely to change, and could result in your local node not functioning properly along with the rest of the network. A more stable test network will be created in a subsequent release milestone.*

## Connecting to the toynet

By default, a fresh build of `livepeer` should connect to the toynet automatically. Simply run:

`livepeer`

The terminal will output `Notifiee - Connected: ...` as it connects to the bootnode.

## Default settings

The following settings are default, and don't need to be provided or changed. However they are provided for documentation in case you are running your own local network and would like to change them.

### Bootnodes

The current bootnodes that are hardcoded can always be found in `/cmd/livepeer/livepeer.go` in the `bootID` and `bootAddr` variable. Check there for the actual nodes your node will try to connect to. The initial values for this were:

  `"12208a4eb428aa57a74ef0593612adb88077c75c71ad07c3c26e4e7a8d4860083b01", "/ip4/52.15.174.204/tcp/15000"`

Your default --datadir is `~/.lpdata/`.

## Visualization (Currently down)

The toynet also hosts a visualization server at 

[http://gateway1-toynet.livepeer.org:8585/](http://gateway1-toynet.livepeer.org:8585/)

Nodes do not report their activity by default to this central server, but if you start livepeer with the `--viz --vizhost http://gateway1-toynet.livepeer.org:8585` options, then your node will report actions to this server.

Pass the `?streamid=<your stream id>` url parameters and view who is broadcasting, consuming, and relaying your stream.