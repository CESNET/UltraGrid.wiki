RTSP server can be run with following commands:

`uv -t <your_capture> -c libavcodec:encoder=libx264 --video-protocol rtsp`

or with audio

`uv -t <your_capture> -c libavcodec:encoder=libx264 --video-protocol rtsp -s <audio_cap> --audio-codec u-law --audio-protocol rtsp`