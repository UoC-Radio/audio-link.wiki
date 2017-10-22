Here are some notes about the design & requirements of this program.

## Thoughts

* sender & receiver modes
  * sender will run on the mastering pc
  * receiver will run on the studio pc to get audio feedback from mastering
* Stream uncompressed (or at least, with lossless compression)
* Use RTP
* probably use a server / client model
  * maybe the sender should be the server?
  * maybe the receiver should be the client?
* maybe need some kind of negotiation for the sample rate, bitrate, channels, etc.
  * ~~maybe use RTSP server for that?~~
  * something simpler with protobuf perhaps (will also negotiate the ports)
