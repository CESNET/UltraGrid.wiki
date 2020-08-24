**Control port API** allows runtime control of various UltraGrid parts. It opens a plain text TCP socket for the control (optionally can also connect to already opened socket).

## Table of Contents

- [Command-line arguments](#command-line-arguments)
  * [Common](#common)
  * [UltraGrid](#ultragrid)
  * [Reflector](#reflector)
- [Control socket usage howto](#control-socket-usage-howto)
  * [Reflector](#reflector-1)
    + [Receiver change](#receiver-change)
    + [Transcoding mode change](#transcoding-mode-change)
    + [Adding and removing output ports](#adding-and-removing-output-ports)
  * [Stat lines](#stat-lines)
  * [SSRC reset](#ssrc-reset)
  * [FEC change](#fec-change)
  * [Volume setting](#volume-setting)
  * [Video Switcher](#video-switcher)
  * [Video postprocess change (receiver only)](#video-postprocess-change--receiver-only-)
  * [Capture filter change (sender only)](#capture-filter-change--sender-only-)
  * [Other - (currently in-)complete reference](#other----currently-in--complete-reference)
    + [Sender only](#sender-only)
    + [Receiver only](#receiver-only)
- [Statistics and events](#statistics-and-events)
  * [Statistics](#statistics)
    + [UltraGrid and transcoding reflector](#ultragrid-and-transcoding-reflector)
    + [Packet reflector](#packet-reflector)
    + [Audio](#audio)
  * [Events](#events)

## Command-line arguments
### Common (UG \& reflector)
<dl>
<dt>--control-port &lt;port&gt;[:0|:1]</dt>
<dd>Defines control socket port to be opened. If <b>:1</b> is appended (eg. --control-port 8000<b>:1</b>), it connects to previously opened socket on localhost as a client (<b>:0</b>, default, starts a server mode). If parameter is absent, dynamic port is opened in a server mode (number can be viewed by pressing <b>'i'</b> in UltraGrid console).</dd>
<dt>--param control-accept-global</dt>
<dd>Allow remote control (by default disabled).</dd>
</dl>

### UltraGrid
<dl>
<dt>--start-paused</dt>
<dd>Starts UltraGrid sender paused.</dd>
</dl>

### Reflector

For reflector usage, please see [[here|Reflector-settings]].

## Control socket usage howto
### Reflector

**Note:** In new UltraGrid there can be also identifier in format <host>:<port> instead of numerical IDs.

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

`port 0 compress JPEG`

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

### SSRC reset

SSRC reset of RTP stream can be done with following command:

`reset-ssrc`

or

`port <n> reset-ssrc`

for transcoding reflector's port <n>

First command resets SSRC both for audio and video stream of the producent (this is not true for distributor by now since it does not support audio yet).

### FEC change

FEC can be changed by following command:

`fec video <new_fec_config_string>`

Format of `<new_fec_config_string>` is exactly the same as passed to **-f** commandline argument.

**Note:** To disable FEC, simply use FEC **none**.

### Volume setting

You can increase/decrease volume of the received audio stream with following commands:

`volume up`

and

`volume down`

You can also use

`mute`

to toggle output audio off and on.

**Note:** These commands work on receiver only.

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

### Other - (currently in-)complete reference

#### Sender only
* pauses sending:

    `pause`

* resumes sending:

    `play`

* restart stream SSRC:

    `reset-ssrc`

Further commands will work on sender only and should not be send to receiver or combined sender/receiver:
    
*  set requested destination port (optionally specifying source port and ports for audio):
    
    `sender-port <TXport> | <videoRXport>:<videoTXport>|<videoRXport>:<videoTXport>:<audioRXport>:<audioTXport>`

*  set requested receiver address:
    
    `receiver <address>`



#### Receiver only

`receiver-port <RXport>|<videoRXport>:<audioRXport>`

Sets source port for received video (audio).

Statistics and events
---------------------

### Statistics

Statistics are not reported by default. To enable statistics reporting, use command:

`stats on`

and

`stats off`

to disable it.

#### UltraGrid and transcoding reflector

Statistics are reported per frame and **cumulatively**.

Format (sender):    `stats SEND <port_id> bufferId <num> droppedFrames <num> nanoPerFrameActual <num> nanoPerFrameExpected <num> sendBytesTotal <num> timestamp <millis_since_unix_epoch> compressMillis <num>`

where
<dl>
<dt>&lt;port_id&gt;</dt>
<dd>is identifier of output port - *default* for UltraGrid, *<host>:<port>* for every output port of transcoding reflector.</dd>
<dt>timestamp</dt>
<dd>timestamp when the statistic was generated (therefore usually the latest timestamp in processing workflow)</dd>
<dt>TODO</dt>
<dd>rest of the keywords</dd>
</dl>

Format (receiver):

`stats RECV bufferId <num> expectedPackets <num> receivedPackets <num> expectedBytes <num> receivedBytes <num> isCorrupted <num> isDisplayed <num> timestamp <millis_since_unix_epoch> nanoPerFrameDecompress <num> nanoPerFrameErrorCorrection <num> nanoPerFrameExpected <num> reportedFrames <num>`

where (excluding keywords explained above):
<dl>
<dt>nanoPerFrameErrorCorrection</dt>
<dd>deFECation time (cumulative)</dd>
<dt>TODO</dt>
<dd>the rest of the keywords</dd>
</dl>

#### Packet reflector

Statistics are reported in 5 second interval.

Format

`stats FWD receivedBytes <num> receivedPackets <num> timestamp <millis_since_unix_epoch>[ portList <port_list>]`

where `<port_list>` is a comma separated list of output ports in format `<host>:<port>`. E.g., *h1.example.org:5004,h2.example.com:8000*. If `<port_list>` is empty (no active output ports), the keyword *portList* is omitted from the line.

#### Audio
Format (receiver):

`stats ARECV volrms0 <dBFS> volpeak0 <dBFS> volrms1 <dBFS> volpeak1 <dBFS>`

Reports values for first and second channel. If mono is received, the values of first channel is copied to second channel.

### Events
TODO
