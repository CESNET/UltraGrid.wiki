**Control port API** allows runtime control of various UltraGrid parts. It opens a plain text TCP socket for the control (optionally can also connect to already opened socket).

**Please note** that the control port API is intended for internal UltraGrid purposes, not for the end users, so do not ask developers for any support.

## Table of Contents

   * [Table of Contents](#table-of-contents)
   * [Command-line arguments](#command-line-arguments)
      * [Common (UG &amp; reflector)](#common-ug--reflector)
      * [UltraGrid](#ultragrid)
      * [Reflector](#reflector)
   * [Control socket usage howto](#control-socket-usage-howto)
      * [Reflector](#reflector-1)
         * [Receiver change](#receiver-change)
         * [Transcoding mode change](#transcoding-mode-change)
         * [Adding and removing output ports](#adding-and-removing-output-ports)
      * [Stat lines](#stat-lines)
      * [Compression](#compression)
      * [FEC change](#fec-change)
      * [Rate limiter](#rate-limiter)
      * [Volume setting](#volume-setting)
      * [Video Switcher](#video-switcher)
      * [Video postprocess change (receiver only)](#video-postprocess-change-receiver-only)
      * [Capture filter change (sender only)](#capture-filter-change-sender-only)
      * [Audio filters (sender only)](#audio-filters-sender-only)
      * [Other - (currently in-)complete reference](#other---currently-in-complete-reference)
         * [Sender only](#sender-only)
         * [Receiver only](#receiver-only)
   * [Statistics and events](#statistics-and-events)
      * [Statistics](#statistics)
         * [Audio](#audio)

## Command-line arguments
### Common (UG \& reflector)

Usage:

    --control-port <port>[:server|:client][:ipv6][:global]

Defines control socket port to be opened. If <b>:c</b> (shortcut for client) is appended (eg. --control-port 8000<b>:c</b>), it connects to previously opened socket on localhost as a client (<b>:s</b>, the default, starts a server mode). If parameter is absent, dynamic port is opened in a server mode (number can be viewed by pressing <b>'i'</b> in UltraGrid console), the same if 0 is used as the port number.

Other params:
<dl>
<dt>ipv6</dt>
<dd>listen with IPv6 instead of default IPv4</dd>
<dt>global</dt>
<dd>bind on all addresses</dd>
</dl>

If none of the above 2 options is used, UG listens on **IPv4** _loopback_-only.

If both **:ipv6** and **:global** is used, connection from both IPv4 and IPv6 are accepted (socket is set **V6_ONLY=0** – accepting both IPv4 and IPv6 whenever supported – unsupported eg. in OpenBSD).

### Reflector

For reflector usage, please see [[here|Reflector-settings]].

## Control socket usage howto
### Reflector

**Note:** In new UltraGrid there can be also identifier in format `<host>:<port>` instead of numerical IDs.

#### Receiver change

`<hostA>` and `<hostB>` have indices 0 and 1. Therefore, if you want to change target from `<hostA>` to X, you would use following message:

`port 0  receiver X`

#### Transcoding mode change

Reflector works in 2 modes - packet reflector and transcoder. Here, for <hostA> it acts like packet reflector and simply forwards incoming packets to it. For hostB it transcodes incoming stream and uses libavcodec (MJPEG) compression.

To transit from one mode to another (first is for packet reflector), use following commands:

`port[0] sock`

and

`port[0] recompress`

Thereafter, if you change first port to a transcoder, you can change compression by message:

`port[0] compress JPEG`

#### Adding and removing output ports

You can also add and remove hosts to reflector by commands:

     root delete-port <id>
     root create-port <host>:<tx_port> <compression>
     root create-port <host>:<tx_port>

-   First command removes port with index <index>. Keep in mind that after that, ports' indices of <index>+1 and higher are decremented by one.
-   Second command appends new output port to the list. By default it is in transcoding mode with compression <compression> (can be "none").
-   The third command creates new output port that retransmits incoming packets to <host> (aka packet reflector).

**Note:** In older UltraGrid versions, the delimiter between <host> and <tx_port> was a space instead of the colon.

### Stat lines
See [[below | Control port API#statistics-and-events]].

### Compression

Compression can be changed with:

`compress <new_compression>`

eg.:

`compress libavcodec:encoder=libx264:bitrate=10M`

### FEC change

FEC can be changed by following command:

`fec video <new_fec_config_string>`

Format of `<new_fec_config_string>` is exactly the same as passed to **-f** commandline argument.

**Note:** To disable FEC, simply use FEC **none**.

### Rate limiter

Rate limiter may be changed with following message"

`sender.transmit TX_msg rate 1M`

You may also use following 2 special values:

    sender.transmit TX_msg rate 0
    sender.transmit TX_msg rate -1

for **unlimited** (0) and **auto** (-1).

### Volume setting

You can increase/decrease volume of the received audio stream with following commands:

`volume up`

and

`volume down`

Audio can be muted or unmuted on either sender or receiver with:

`[un]mute-{sender|receiver}`


### Video Switcher

UltraGrid can be started in a mode when multiple inputs are connected and UltraGrid is run with a switcher metacapture as described [[here|Video Switcher]]. Then, control command is this:

`capture.data 0`

to select first input (indexed from zero)

### Video postprocess change (receiver only)

UltraGrid can change video postprocessor on fly with following command:

`postprocss <new_video_postprocess>`

eg.

`postprocess border:width=10:color=#ff0000`

to border.the video with 10 px red border.

When you do not want to use any video postprocessor, use following command

`postprocess flush`

### Capture filter change (sender only)
    capture.filter mirror            # add capture filter
    capture.filter blank:0:0:200:100 # add capture filter
    capture.filter delete 0          # delete first capture filter
    capture.filter flush             # flush all capture filters

### Audio filters (sender only)

An audio filter can be added using
```
audio.sender.filter <filter_name>:<config>
```
Individual  filters can be then controlled using the `audio.sender.filter.data[n]` key.
For example to adjust the delay to 5s for the delay filter:
```
audio.sender.filter.data[0] 5000
```

### Other - (currently in-)complete reference

#### Sender

* `reset-ssrc` was removed 8th Apr '26
    

Further commands will work on sender only and should not be send to receiver or combined sender/receiver:
    
*  set requested destination port (optionally specifying source port and ports for audio):
    
    `sender-port <TXport> | <videoRXport>:<videoTXport>|<videoRXport>:<videoTXport>:<audioRXport>:<audioTXport>`

*  set requested receiver address:
    
    `receiver <address>`



#### Receiver

* set AV delay in ms (positive - audio is delayed, negative - video is delayed

    `av-delay <delay>`


Statistics and events
---------------------

### Statistics

Statistics are not reported by default. To enable statistics reporting, use command:

`stats on`

and

`stats off`

to disable it.

#### Audio
Format (receiver):

`stats ARECV volrms0 <dBFS> volpeak0 <dBFS> volrms1 <dBFS> volpeak1 <dBFS>`

Reports values for first and second channel. If mono is received, the values of first channel is copied to second channel.

