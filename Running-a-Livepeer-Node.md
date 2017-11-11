## Local Mode

Local mode is great for trying out Livepeer.  Make sure you have [installed the Livepeer node](https://github.com/livepeer/go-livepeer#installing-livepeer) and installed `ffmpeg`.

* Start Livepeer: `./livepeer -bootnode -offchain -v 4`
* Start a new RTMP stream.  
  * You can use OBS (broadcast to `rtmp://localhost:1935/movie`)
  * You can also use ffmpeg.  For OSX, `ffmpeg -f avfoundation -framerate 30 -pixel_format uyvy422 -i "0:0" -s 1280:720 -vcodec libx264 -tune zerolatency -b 6000k -x264-params keyint=60:min-keyint=60 -acodec aac -ac 1 -b:a 96k -f flv rtmp://localhost:1935/`
* Get the manifestID: `curl localhost:8935/manifestID` . You should see a long string that represents the manifestID.
* Play the stream
  * You can use ffplay: `ffplay http://localhost:8935/stream/{manifestID}.m3u8`
  * You can use the [webplayer](http://media.livepeer.org/player.html)