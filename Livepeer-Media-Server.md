The Livepeer Media Server (LPMS) is an open source live streaming media server. The LPMS provides an easy-to-use interface to publish live video streams, and to quickly convert them into all the necessary formats to reach all the popular devices and browsers on the planet. It offers the following features:

* Transcoding - multiple popular codecs supported.
* Transrating - multibitrate support and adaptive streaming.
* Transmuxing - packaging into multiple formats and delivery protocols.
* DVR/Recording options
* RTMP and HLS interfaces
* Thumbnail generation
* (More on the [roadmap](Roadmap))

While it can be run independently if you would like to architect your own streaming solution, it is meant to be run on nodes that form the Livepeer Network. The network takes care of propagating a stream to multiple nodes so they can efficiently transcode the content into all formats, and distribute the resulting streams to viewers on the network or CDNs. 

Many existing media server products are closed and proprietary. The Livepeer protocol and incentives align interests for the creation and maintenance of a great open source media server, which can stay up to date and benefit from community contributions over time.

## Technical Details

LPMS is a work in progress, but it is currently built on top of the following open source technologies.

* [FFMPEG](https://ffmpeg.org/) - Flexible utility for converting audio and video files into different encodings and packaging formats.
* [Joy4](https://github.com/nareix/joy4) - Go media server project with RTMP implementation.

LPMS is developed in Go and is an open project always looking for contributors. It is currently being spiked as part of the [livepeer node](https://github.com/livepeer/go-livepeer) proof of concept, but will be extracted out into its own project shortly.

## Get Started
Visit the [repo](https://github.com/livepeer/lpms) for a guide to get started with LPMS 