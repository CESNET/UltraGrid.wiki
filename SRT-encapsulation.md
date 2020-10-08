SRT encapsulation
=================

Right now, SRT cannot be used directly, but UltraGrid packets can be encapsulated inside srt packets, setup utilizing _srt-live-transmit_ is following:

1. generate video signal

       uv -t testcard -P 5050

2. encapsulate outbound UltraGrid packets inside SRT (on _sender_)

       srt-live-transmit udp://:5500 srt://recieverIP:5600

3. on the _receiver_, decapsulate the SRT packets for UltraGrid

       srt-live-transmit srt://:5600 udp://:5004

4. run UltraGrid display as usual

       uv -d sdl

Thanks Alan Latteri for this setup!

### Native SRT transport
The implementation of native SRT transport is on the way, it can be tested from UltraGrid branch [**wip-srt**](https://github.com/CESNET/UltraGrid/tree/wip-srt). Currently, only message mode is supported (which means it won't interoperate with different SRT software), video is only available. It also needs compressed video (performance is poor for uncompressed). Usage:

    sender$   uv -t testcard -c libavcodec --video-protocol srt <receiver>
    receiver$ uv -d gl --video-protocol srt                     # no address must be given!

**Note:** The peer address must be given at one UltraGrid end only (no matter which one).
