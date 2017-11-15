This page contains tips for developing on Livepeer.

## Private Testnet
The private testnet contains a private Ethereum network (id=858585) and a Livepeer network. This network is meant for internal testing. The protocol smart contract is frequently re-deployed, thus the contract address frequently changes.

#### Deploy new protocol contract:
1.  Make sure the [private Ethereum network](http://eth-testnet.livepeer.org) is up and running.
2.  Connect a local Geth node to the testnet.  (something like `geth --bootnodes "enode://0f06da084e2428edb3f06f4170e621c410c6b3e8000306bbe88ec7e05ce7a5b8c20949b24b77171951e9301484a00fada0a78d8f416c687c7d8e53f5bb32fc6f@18.216.122.204:30303" -rpc -rpcapi 'personal,account,eth,web3,net' -targetgaslimit 6700000 --networkid 858585 --datadir ./ethdata -unlock 0xcc2422601e5e386549970f7c89bfe8c770ec60a6 console`, make sure bootnodes and account match)
3.  Make sure the account has Ether (`web3.eth.getBalance()`).  Use the [faucet](http://eth-testnet.livepeer.org/) to get new test Ether.
4.  Make sure the verificationCodeHash matches the latest archive.zip in [verification-archive](https://github.com/livepeer/verification-computation-archive)
5.  Make sure the solvers array is filled properly (solver Eth address you plan to use)
6.  Run truffle migrate (`truffle migrate --network=lpTestNet`) in the protocol repo

Watch out for:
1.  Make sure the Geth and Truffle versions are always on the latest version
2.  Gas limit should be above 6.7MGas, gas price should be below 4Gwei