General
-------

Enter the directory which contains the binary file `uv`:

`cd ultragrid/bin`

Help on command line options can be obtained by issuing:

`./uv`

or

`./uv -h`

The command to must be followed by the other party's IP. It may look like

**`./uv`**` -t decklink:0:6:2vuy -d decklink:1 -s portaudio:1 -r portaudio:2 -c FastDXT -m 8500 `**`192.0.43.10`**

Notes on receivers:

-   OpenGL should provide less load on the display machine

Sender setting
--------------

To send data, use the option `-t help`. This will give you the selection of avalible sources (e.g. `decklink`)

`./uv -t help`

After you have selected the source, you need to set it up for the correct input data. Further options can be obtained by typing <device>`:help`:

`./uv -t decklink:help`

Choose the suitable setting (colon-separated), you may run your sender by adding the reciever's IP address

`./uv -t decklink:0:6:2vuy 192.0.43.10`

`./uv -t decklink:0:2:RGBA www.example.com`

Reciever setting
----------------

To recieve data, use the option `-d help`. This gives you the avalible displays.

`./uv -d help`

Select the display you like and appending it to the command, adding `:help` to the device's name.

`./uv -d `<device>`:help`

Select the arguments (if any), add them (colon-separated) with the source's IP address:

`./uv -d decklink:0 192.0.43.10`

`./uv -d dvs example.com`

If you want to use **gl**, you will run this command within your graphical environment

`./uv -d gl `<sourceIP>

Using Jumbo frames
------------------

To work with uncompressed HD, you need to have **Jumbo frames** enabled along the whole path. To be sure, try `ping` the other party:

`ping -M do -s 9000 `<other_party_ip>

Also you must set UltraGrid to use these frames by adding option `-m 8500`.

DXT Compression
---------------

To compress the video, use the option `-c` with one of the following parameters

-   `FastDXT` -
-   `RTDXT:DXT1` -
-   `RTDXT:DXT5` - a bit more exacting version of DXT, with lower compression ratio, but higher quality.

The resulting command may look like

`./uv -t decklink:0:6:2vuy -c RTDXT:DXT1 192.0.43.10`

Decompression is done automatically, but the reciever is required to use the **gl** display.

Audio
-----

To send audio, use the option `-s`. Currently you can choose either `embedded` or `portaudio` devices.

-   `embedded` - grab audio from the device currently used for video
-   `portaudio` - use system sound, you can view usable audio devices by entering -r help. You can specify other portaudio device than default by appending its index (eg. portaudio:2).

To recieve audio, use the `-r` option. (type in `-r help` to list the options)

-   `embedded` - output audio embedded with video stream (in SDI)
-   `portaudio` - use system output, you can view usable audio devices by entering -s help. You can specify other portaudio device than default by appending its index (eg. portaudio:3).

Examples
--------

### General usage

**DeckLink, 8bit, 29.97FPS, uncompressed 1080i**

`./uv -t decklink:0:6:2vuy -m 8500 192.0.43.20 # sender`
`./uv -d decklink:0:6:2vuy 192.0.43.10 # reciever`

**Centaurus, 10bit, 29.97FPS, uncompressed 720p**

`./uv -t dvs:4197:DVS10 -m 8500 192.0.43.20 # sender`
`./uv -d dvs:4197:DVS10 192.43.10 # reciever`

**Reciever SDL, 8bit, 720p**

`./uv -d sdl:1280:720:UYVY 192.0.43.10`

Note 1: on receiver, you can usually skip the config string, eg. -d decklink/sdl should be sufficient.

Note 2: Also note that modes' indices can vary among systems, so you should enter the one you got by calling -t <driver>:help.

### Compression

**Sender, Centaurus, 8bit, compressed via FastDXT**

`./uv -t dvs:37:UYVY -c FastDXT 192.0.43.20`

**Sender, Centaurus, 8bit, compressed via RTDXT using DXT1 codec**

`./uv -t dvs:37:UYVY -c RTDXT:DXT1 192.0.43.20`

**Sender, Centaurus, 8bit, compressed via FastDXT using codec DXT5_YCoCg**

`./uv -t dvs:37:UYVY -c RTDXT:DXT5 192.0.43.20`

**Reciever GL, 8bit, 1080i** ./uv -d gl 192.0.43.10

### Audio

**Transmit also sound with the SDI signal**

`./uv -t decklink:0:6:2vuy -s embedded 192.0.43.20 # sender`
`./uv -d decklink:0:6:2vuy -r embedded 192.0.43.10 # reciever`

**Send system's default audio, without any video stream**

`./uv -s portaudio 192.0.43.20 # sender`
`./uv -r portaudio 192.0.43.10 # reciever`

or you can specify different audio device offered by Portaudio:

`./uv -r portaudio:3 192.0.43.10 # you can list them with -r/-s help`
