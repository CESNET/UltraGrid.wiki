General
-------

Open the `terminal` and navigate to the directory which contains the binary file `uv`:

`cd ultragrid/bin`

Help on command line options can be obtained by issuing:

`./uv`

or

`./uv -h`

The command to must be followed by the other party's IP (if not issued with `help`). It may look like

**`./uv`**` -t decklink:0:6:2vuy -d decklink:1 -s 1 -r 2 -c FastDXT -m 8500 `**`192.0.43.10`**

Notes on receivers:

-   OpenGL should provide less load on the display machine

Sender setting
--------------

To send data, use the option `-t`. '-t help' will give you the selection of avalible drivers (e.g. `decklink`)

`./uv -t help`

After you have selected the capture card driver, you need to set it up for the correct input data. Correct options can be obtained by typing <device>`:help`:

`./uv -t decklink:help`

Choose the suitable setting (colon-separated), and append MTU seeting and receiver's IP address

`./uv -t quicktime:0:6:2vuy -m 8500 192.0.43.10`
`./uv -t quicktime:1:2:RGBA -m 8500 example.com`

Reciever setting
----------------

To recieve data, use the option `-d help`. This gives you the avalible displays.

`./uv -d help`

Select the display you like and appending it to the command, adding `:help` to the device's name.

`./uv -d `<device>`:help`

Select the arguments (if any), add them (colon-separated) with the source's IP address:

`./uv -d decklink:0 -m 8500 192.0.43.10`
`./uv -d quicktime:65871 -m 8500 example.com`

If you want to use **gl** as display device, type following command

`./uv -d gl `<SenderIP>

Uncompressed HD
---------------

To work with uncompressed HD, you need to have **Jumbo frames** enabled along the whole path. To be sure, try `ping` the other party:

`ping -s 8500 `<other_party_ip>

Also you must set UltraGrid to use these frames by adding option `-m 8500`.

DXT Compression
---------------

To compress the video, use the option `-c FastDXT`. The resulting command may look like:

`./uv -t decklink:0:6:2vuy -c FastDXT -m 8500 192.0.43.10`

Decompression is done automatically, but the reciever is required to use the **gl** display.

Audio
-----

To send audio, use the option `-s`. Currently you can choose either `embedded` or `portaudio` devices.

-   **embedded** - grab audio from the device currently used for video
    -   *important* - when you grab audio from QuickTime, you has to specify also audio input device in -t parameter, see -t help. This is not needed for receiving.
-   **portaudio** - use Portaudio

To recieve audio, use the `-r` option. (type in `-r help` to list the options)

Examples
--------

### Uncompressed HD

**Linux sender, 10bit @ 1.5Gbps**

`./uv -t hdtv -m 8500 `*<target_ip>*

**Linux receiver, SDL, 10bit @ 1.5Gbps**

`./uv -d sdl -m 8500 `*<source_ip>*

**Linux receiver, OpenGL, 10bit @ 1.5Gbps**

`./uv -d gl -m 8500 `*<source_ip>*

**MacOS X receiver, OpenGL, 10bit @ 1.5Gbps**

`./uv -d gl -m 8500 `*<source_ip>*

**MacOS X sender, 8bit @ 1.2Gbps**

`./uv -t quicktime -m 8500 -b 8`*<target_ip>*

**Linux receiver, SDL, 8bit @ 1.2Gbps**

`./uv -d sdl -m 8500 -b 8 `*<source_ip>*

**Linux receiver, OpenGL, 8bit @ 1.2Gbps**

`./uv -d gl -m 8500 -b 8 `*<source_ip>*

**MacOS X receiver, OpenGL, 8bit @ 1.2Gbps**

`./uv -d gl -m 8500 -b 8 `*<source_ip>*

MacOS X produces progressive frame, thus a `-p` parameter must be added when receiving on both Linux and MacOS X. Also, 10bit video format produced on MacOS X is currently not compatible with SW displaying.

### Compressed HD

**Linux sender, DXT @ 250 Mbps**

`./uv -t hdtv -m 8500 -c `*<target_ip>*

**MacOS X sender, DXT @ 250 Mbps**

`./uv -t quicktime -m 8500 -b 8 -p -c `*<target_ip>*

**Linux receiver, DXT @ 250 Mbps**

`./uv -d dxt -m 8500 `*<source_ip>*

**MacOS X receiver, DXT @ 250 Mbps**

`./uv -d dxt -m 8500 `*<source_ip>*

### SAGE

Make sure you have properly adjusted sage application configuration file named ultragrid.conf in current directory, prior to running UltraGrid receiver.

**Linux sender, 10bit @ 1.5Gbps**

`./uv -t hdtv -m 8500 `*<target_ip>*

**Linux receiver, SAGE, 10bit @ 1.5Gbps**

`./uv -d sage -m 8500 `*<source_ip>*

**MacOS X sender, 8bit @ 1.2Gbps**

`./uv -t quicktime -m 8500 `*<target_ip>*

**Linux receiver, SAGE, 8bit @ 1.2Gbps**

`./uv -d sage -m 8500 -b 8 `*<source_ip>*

### iHDTV mode

'''MacOS X sender, 10 bit v210, single 10GE link

`./uv -t quicktime -i `*<target_ip>*

'''MacOS X sender, 10 bit v210, two 1GE links

`./uv -t quicktime -i `*<target_ip_1>*` `*<target_ip_2>*

'''MacOS X receiver, receiving anything

`./uv -d kona -i`

'''MacOS X receiver, receiving from a just single ip

`./uv -d kona -i `*<source_ip>*

'''MacOS X receiver, receiving from two distinct ips (needs some additional testing)

`./uv -d kona -i `*<source_ip_1>*` `*<source_ip_2>*

### Audio support

Audio is enabled using command line switches `-r `<device number> and `-s `<device number>, where `-r` stands for receiver and `-s` stands for sender. Both switches take a numerical parameter, specifying which output/input audio device to use. Special value of `-1` can be used to specify a "default" device. The audio devices list is printed, when parameter list is specified instead of a device number. The default input device is marked using `(*i)` and the default output device using `(*o)`. Examples of available devices on Mac Pro and PC with Linux OS are depicted below.

Examples of usage:

-   list all available audio outputs

` uv -r list`
`     `

-   list all available audio inputs

` uv -s list`
`     `

-   send audio data using input audio device number 2 to the IP address 10.0.0.1

` uv -s 2 10.0.0.1`
`     `

-   receive audio data from IP address 10.0.0.1 and play it using the default audio output device

` uv -r -1 10.0.0.1`
