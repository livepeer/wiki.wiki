# Getting Started

## Introduction

This document is a recipe for how to get started broadcasting on Livepeer.

The document will explain what basic equipment you will need to start.

It will also provide a very simple step-by-step method to install and configure the required software.

If you have any feedback on this, please send to me at chris at livepeer dot org.

## Equipment

In order to create a broadcaster node using [Livepeer](http://livepeer.org) and Open Broadcast Studio ([OBS](http://obsproject.com)) you will need:

- 1 x laptop / desktop / server

  - running Linux or _Apple Mac_

    - binaries are compiled for x86-64

    - requires _MacOS 10.10_ or above

  - connected to internet with at least 348kbps upload bandwidth

    - the minimum bitrate possible to stream from  [OBS](http://obsproject.com) is 232kbps
    - We recommend 50% contingency when streaming due to _network instabilities_.
    - wired Ethernet connection is typically more stable, although Wi-Fi_ / 4G / 3G are also good

  - with power supply (_battery_ or _mains power supply_)

## Method

### Create a streaming node using Livepeer.

#### Download livepeer software

- Go to [go-livepeer software release page](https://github.com/livepeer/go-livepeer/releases)

- Download the .zip file corresponding to your operating system (Linux = linux, _Mac_ = _darwin_)

- Extract the content of the .zip file into your _favourite folder_

#### Run livepeer

- open a command-line-interface (such as terminal) in your _favourite folder_

- run the following command:

```
./livepeer -rinkeby -v 6
```

`-rinkeby` is to connect to the Rinkeby Ethereum Testnet. If you would like to connect to the mainnet system, remove this section.

`-v 6` is to output the highest level of logging

- create a _Passphrase_

  - `When you type, no characters will appear on the screen.`
  - This is used to **lock** and **unlock** your account, so _**keep it safe**_
  - You will be asked for this _every time_ you start running the node.
  - Enter this _Passphrase_ twice to validate

- enter the _Passphrase_ again (!)

  - This unlocks the account

When you see the following message, then the streaming node is running:

```
LPMS Server listening on rtmp://127.0.0.1:1935
```


_Sometimes you will see error messages about transaction gas limit, this is due to an error in the Ethereum node gas estimator on Rinkeby. You can use `-gasLimit 4000000` to hard code the gas amount used per transaction._

#### Configure livepeer

- open another command-line-interface in your _favourite folder_

- run livepeer_cli by executing the following command:

```
./livepeer_cli
```

  - This will display the configuration of the node
  - Also, this provides a richer _menu-based_ command-line-interface to help you to get started

- get test Ethereum (if you are connected to the mainnet, this will be real Ethereum)

  - this method requires access to an account on [twitter](http://www.twitter.com), [facebook](http://www.facebook.com) or [google+](http://plus.google.com). This is to stop automated trolls from attacking parts of the network.

  - If you do not have this, you can ask a friend on [Livepeer's Discord channel](https://discord.gg/7wRSUGX) to send you some test ETH

  - so, you copy the ETH Account from the NODE STATS to your clipboard.

     - This is a hexadecimal string starting with 0x, such as `0x0dDB225031cCB58fF42866f82D907F7766899014`
     - *Make a note of this, because you will be using it a lot.*

  - Go to [twitter](http://www.twitter.com), [facebook](http://www.facebook.com) or [google+](http://plus.google.com)

    - Twitter is easiest, if you have an account already.

  - create a new *public* post containing the ETH Account in the text of the post

    - For example for [Livepeer TV](https://twitter.com/LivepeerTV/status/974727781836820480)

  - copy the URL for the post to your clipboard

    - For Twitter, select _Copy link to tweet_ on the right hand side of the _tweet_

  - open [Rinkeby Faucet](http://faucet.rinkeby.io) in a browser

  - paste the _URL_ for the post into the field, and click _**Give me Ether**_

    - This will transfer some test _Ethereum_ into your _ETH Account_
    - This can take up to 10 minutes to arrive, but often happens in seconds, maybe faster

- validate that you have received the _Ethereum_

  - open [Etherscan's Rinkeby Explorer](https://rinkeby.etherscan.io) in a browser

  - paste the _ETH Account_ into the search bar

  - view your balance in the _ETH Account_.

    - There should now be 1 transaction
    - If you do not have any Ethereum in your account, contact the [Livepeer Team](https://discord.gg/7wRSUGX) and someone there will be happy to help you get some test _Ethereum_.

- deposit ETH into your broadcaster account

  - this deposit covers your broadcasting costs

  - enter `12` into `livepeer_cli` to select `12. Deposit (ETH)` (this number might vary)

  - enter an _amount_ you would like to _**deposit**_ in WEI, and press return 
    - Suggestion: 1000000000000000000 WEI or 1 ETH
    - This can take _up to 10 minutes_ to arrive, but often happens in seconds, _maybe faster_
    - You can use [Etherscan's Rinkeby Explorer](https://rinkeby.etherscan.io) to view the details of your _ETH Account_.
    - There should now be 2 transactions
- If on testnet, enter `15` into `livepeer_cli` to select `15. Set broadcast config` (this number might vary)
  - enter `300` (this will prevent you from being paired with an unmaintained transcoder)
- Initialize the round through the `livepeer_cli` by selecting `5. Invoke initialize round`

### You are now ready to broadcast on Livepeer.

### Download and install [OBS](http://obsproject.com)

- follow the excellent instructions at [OBS Project Home Page](http://obsproject.com)

### Configure [OBS](http://obsproject.com) to broadcast on Livepeer

#### Launch [OBS](http://obsproject.com) software

- if you are opening for the first time, cancel the configuration _wizard_

- Click _Settings_ in the bottom right hand corner of the screen.

- Select _Stream_ from the menu on the left of the "Settings" window

- Under _Stream Type_ select Custom Streaming Server

- for URL, put `rtmp://localhost:1935`

- Click _Output_ from the menu on the left of the "Settings" window

- Under "Output Mode", select "Advanced"

- Set the "Encoder" to "x264" , "Rate Control" to "CBR" and "Keyframe Interval" to 4

- Click "OK" to close the "Settings" window

- Under "Sources" click the + and select **Text (Freetype 2) 2**

- Click _**OK**_

- In the _Text_ field type `HELLO WORLD`

- Click _**OK**_

**Note:** If you want to broadcast video, you need to select "Video Capture Devices" in "Sources" and select your camera.

### Start broadcasting and monitoring

- Ensure livepeer is running (see instructions above)

- Click _Start Streaming_ in [OBS](http://obsproject.com).

```
You are now streaming using Livepeer
```

- Open your terminal window to view your stream using ffplay: `ffplay http://localhost:8935/stream/<your-stream-id>.m3u8`

- Alternatively, you can use any existing video player like Safari browser, or VLC to view the stream, by pasting the above URL into the URL bar or location field.

- If you would like the outside world to be able to view your stream, open up port 8935 publicly, and share your machine's IP or DNS address to a viewer so they can play your stream at `http://<your-ip-or-hostname>/stream/<your-stream-id>.m3u8`. Put a CDN in front of your node to reach many users at scale. *Instructions coming soon for configuring popular CDNs for this purpose.*

#### You should see HELLO WORLD on a black screen.

If you get an error message `This broadcast is currently offline`, contact the [Livepeer Team](https://discord.gg/7wRSUGX) who can help you to debug.

After this, you are free to stream whatever content you want to configure in [OBS](http://obsproject.com).

Personally, I love to add cameras and microphones to [OBS](http://obsproject.com), and broadcast some lovely things at [Livepeer TV](http://www.livepeer.tv). [For more details, check out this post in Livepeer's forum](https://forum.livepeer.org/t/livestreaming-in-full-hd-stereo-entry-level/182).

You might also want to talk to the community at [OBS Project](http://obsproject.com).