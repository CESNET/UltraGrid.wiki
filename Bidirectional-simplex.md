In this setup, you will use two Ultragrid instances, one for transmission, second for receiving. You can start UltraGrid simply by entering devices' individual configurations. The thing that needs to be kept in mind is that you have to specify explicitly ports at least for one instance. By default, UltraGrid uses RTP port 5004 for audio and 5006 for video. Thus, the pair of _source_ ports of the transmitter need to be changed (otherwise, you will need to change TX ports also on the remote machine), eg. to:

`computer1$ ./bin/uv -t decklink:1:8 -s analog -c jpeg:90 -l 500M 147.251.240.74 -P `**`5104`**`:5004:`**`5106`**`:5006 # capture`

`computer1$ ./bin/uv -d decklink:2:5 -r embedded 147.251.240.74                                         # display`

Please notice the ports 5104 and 5106 are substitutes for the default ones, the syntax is <video_rx>:<video_tx><audio_rx>:<audio_tx>.
