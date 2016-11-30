[Category:End-User Applications and Hardware](/Category:End-User_Applications_and_Hardware "wikilink") __TOC__

End-User Applications and Hardware Overview
-------------------------------------------

Here's an overview of setup at capture - send - receive - display parts. Details can be found in respective sections below. [center|thumb|300px|HD processing scheme (version 2). [Full size](Media:HD-scheme-v2.png "wikilink"). It is also available as [PDF](/Media:HD-scheme-v2.pdf "wikilink").](/Image:HD-scheme-v2.png "wikilink")
**Sending part:**

-   HD camera with analog output as a source
-   Hardware conversion of analog HD source to HD-SDI
-   Hardware capture of HD-SDI
-   [Software](/#Software "wikilink") encapsulation into IP
-   Sending using [10GE cards](/Networking#NICs "wikilink") (discussed in section [Networking](/Networking "wikilink"))

**Receiving and display part:**

-   Reception using [10GE cards](/Networking#NICs "wikilink") (discussed in section [Networking](/Networking "wikilink"))
-   [Software](/#Software "wikilink") decapsulation from IP
-   One of display methods described [below](/#Display "wikilink").

Multiplication infrastructure planned for StarLight is shown in [StarLight section of Networking](/Networking#Setup_in_StarLight "wikilink") page.

Hardware
--------

### Source

The goal of the source side is to provide uncompressed HD video to PCI bus with as low latency as possible.

-   SONY [HVR-Z1E](http://www.visual.cz/index.php?site=detail&table=produkty&id=118) or \[<http://www.visual.cz/index.php?site=detail&table=produkty&id=111&menu>= HDR-FX1\] outputting analog component HD video ([HVR-Z1E Manual](http://www.docs.sony.com/release/HDRFX1.pdf))
-   [AJA HD10A](/AJA_HD10A "wikilink") converting analog HD input to HD SDI output
-   [DVS Centaurus](/DVS_Centaurus "wikilink") card uncompressing HD from SDI to PCI bus

### Display

For display part, there are several possibilities that will be tested and compared.

*Alternative 1:*

-   [DVS Centaurus](/DVS_Centaurus "wikilink") card taking the raw HD video outputting HD SDI video
-   [AJA HDP](/AJA_HDP "wikilink") converting from SDI to DVI
-   Sony 23" model [SDM-P234](/SDM-P234 "wikilink") which is supposed to work with AJA HDP in frame-locked mode

The alternative 1 is the most expensive alternative (because of involving expensive [DVS Centaurus](/DVS_Centaurus "wikilink") and not so expensive [AJA HDP](/AJA_HDP "wikilink")), but it should pose least load on the computer running [UltraGrid](/UltraGrid "wikilink"). Also with the Sony monitor, it should provide frame-locked pixel-precise HD display, i.e. the best display quality.

*Alternative 2:*

-   [DVS Centaurus](/DVS_Centaurus "wikilink") card taking the raw HD video outputting it on DVI output

This should provide the same load on the computer running [UltraGrid](/UltraGrid "wikilink") as alternative 1. However, there are two possible problems: (1) DVI output on the [DVS Centaurus](/DVS_Centaurus "wikilink") cards is shown in photographs but it is not documented in specifications so we don't know if it works and how, (2) it won't probably provide the same precision as [AJA HDP](/AJA_HDP "wikilink"), at least it's highly probable it won't be frame-locked.

*Alternative 3:*

-   Software display only

This is the least expensive alternative, as [AJA HDP](/AJA_HDP "wikilink") and especially [DVS Centaurus](/DVS_Centaurus "wikilink") is not needed. However, it might pose inacceptable load on the machine running [UltraGrid](/UltraGrid "wikilink") and performance evaluation is needed.

### Convertors

**DVI to HD-SDI**

-   [Doremilabs XDVI-20](http://www.doremilabs.com/products/XDVI-20.htm)
    -   tested, unstable :( (you can kill it with the IR remote control!)
-   [Gefen DVI to HD-SDI Conversion Box](http://www.gefen.com/kvm/product.jsp?prod_id=3183)
    -   untested, discontinued
-   [Gefen DVI to HD-SDI scaler](http://www.gefen.com/kvm/product.jsp?prod_id=3874)
    -   untested, doesn't support 1920x1200 input thru DVI
-   [Miranda DVI-RAMP2](http://www.miranda.com/product.php?i=347&l=1)
    -   untested, looks very promising, supports even dual-link DVI

Software
--------

### UltraGrid

The software takes uncompressed HD video from PCI, encapsulates it into RTP according to [draft-ietf-avt-uncomp-video-06](http://csperkins.org/ultragrid/publications/draft-ietf-avt-uncomp-video-06.txt) (and/or [RFC3497](http://www.zvon.org/tmRFC/RFC3497/Output/index.html)) and sends it to the network.

-   [UltraGrid](/UltraGrid "wikilink") with modification that are needed to work with given HW

### Ultragrid bootable DVD

The Ultragrid bootable DVD image may be downloaded from <http://sitola.fi.muni.cz/files/suse-dvs-bootable-20061214.iso>.

Howto Guides
------------

-   [Howto on registering the card](/DVS_Centaurus#Our_experiences "wikilink") (... in order to use [Centaurus](/DVS_Centaurus "wikilink") card, it must be registered!)
-   Notes on [creating](/creating "wikilink") and [using](/using "wikilink") the DVD image.

Generic detailed step by step guides:

-   [for HD sender](/HD_Sender_Setup "wikilink")
-   [for HD receiver](/HD_Receiver_Setup "wikilink")

Latency Measurements
--------------------

The total end to end latency in a laboratory setup with software only display and both computers on the same 10GE Cisco Catalyst 6506 switch was 175±5 ms.

We have also measured part-wise latencies: 4 fields are buffered on the capture card (66.7 ms, the 2 fields reported by DVS did not work!), 10b to 8b down-sampling (7±0.5 ms), de-interlacing (7±0.5 ms), software display (41±0.5 ms), LCD display delay (25 ms). This counts up to 147 ms and we are attributing the remaining delay (28ms) to camera and component to HD-SDI converter processing, sender processing, buffering on network interfaces and in networking stack of the operating system, and to the processing on the graphics card.

It is worth noting that the duration of down-sampling and de-interlacing corresponds to memory copying speed (approx. 1 GBps on testbed machines, one frame has approx. 5 MB in 10 bit and 4 MB in 8 bit per color plane depth). On sender box, the CPU load was approximately 25%, while the receiver box showed 72% CPU load on average.

Additional Information and Available Hardware
---------------------------------------------

Furthere information on [available additional hardware](/available_additional_hardware "wikilink").
