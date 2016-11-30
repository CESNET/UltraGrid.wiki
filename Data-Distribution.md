[Category:Data Distribution](/Category:Data_Distribution "wikilink")

Video Multiplication Overview
-----------------------------

For multiparty videoconferencing, the video needs to be multiplicated to all the participatns. The following possibilities will be considered and tested for the iGrid demo:

-   software reflector or distributed reflector (called active element)
    -   choice will be made depending on whether single reflector will be capable of duplication 1.5 Gbps stream or not
-   L1 optical splitter

Theoretically, there are other possibilites available, that are not *currently* considered (but might be reconsidered in course of time):

-   port monitoring on some 10GE switch
-   traffic multiplication using multicast or broadcast on some switch

Multiplication infrastructure planned for StarLight is shown in [StarLight section of Networking](/Networking#Setup_in_StarLight "wikilink") page.

Reflector
---------

### Performance evaluation using 1GE

Preliminary *forwarding performance* evaluation results of the reflector are available as [PDF](/Media:Perf-1rum-1GE.pdf "wikilink"). It shows behavior of various implementations with respect to stream bandwidth and packet size. According to experiences with reflector as measured in Eva Hladka's dissertation, the forwarding performance is lower bound on total traffic when replicating, i.e. reflector performs better when replicating (when comparing total bandwidth utilized!).

### Performance evaluation using 10GE

We've made several tests of reflector on both AMD64 (dual Opteron) and IA32 (dual Xeon) at 1000 Mbps through 2300 Mbps with 100 Mbps step using packets with size of 6000 B, 7000 B, 8000 B, 9000 B, and 9400 B. In all cases, MTU of the link was 9500 B. Each test was running for 180 seconds. Results are show in graphs for [AMD64](/Media:opteron.pdf "wikilink") and [IA32](/Media:xeon.pdf "wikilink").

Network setup for testing is described in [Networking\#NICs](/Networking#NICs "wikilink").

Testbed configurations were as follows:

`                           AMD64`
`        __________________________________________`
`       |                                          \`
`       V                                           \`
`   receiver / sender  ------------------------>  reflector`
`       ^                                           /`
`       |__________________________________________/`
`2x AMD Opteron 250 (2.4 GHz)               2x AMD Opteron 250 (2.4 GHz)`
`2 GB RAM                                   2 GB RAM`
`Chelsio in PCIX 100MHz/64-bit              Chelsio in PCIX 133MHz/64-bit`

`                           IA32`
`        __________________________________________`
`       |                                          \`
`       V                                           \`
`   receiver / sender  ------------------------>  reflector`
`       ^                                           /`
`       |__________________________________________/`
`2x AMD Opteron 250 (2.4 GHz)               2x Intel Xeon 2.4 GHz, noHT`
`2 GB RAM                                   1 GB RAM`
`Chelsio in PCIX 133MHz/64-bit              Chelsio in PCIX 100MHz/64-bit`

#### Packet rates for packets with size of 9400 B

-   2200 Mbps =&gt; 30674 pps
-   2100 Mbps =&gt; 29280 pps
-   2000 Mbps =&gt; 27887 pps
-   1900 Mbps =&gt; 26493 pps
-   1800 Mbps =&gt; 25097 pps
-   1700 Mbps =&gt; 23704 pps
-   1600 Mbps =&gt; 22310 pps
-   1500 Mbps =&gt; 20915 pps
-   1400 Mbps =&gt; 19521 pps
-   1300 Mbps =&gt; 18127 pps
-   1200 Mbps =&gt; 16732 pps
-   1100 Mbps =&gt; 15338 pps
-   1000 Mbps =&gt; 13943 pps

#### Results focused on maximum achievable bandwidth for packets with size of 9400 B

rum-ultra, AMD64 (2x AMD Opteron 250 @ 2.4 GHz, PCIX 133MHz/64b)

-   2100 Mbps =&gt; 1.36 %
-   2000 Mbps =&gt; 0.59 %
-   1900 Mbps =&gt; 0.11 % (5151 out of 4768691 packets lost)
-   1800 Mbps =&gt; 0.013 % (590 out of 4517493 packets lost)
-   1700 Mbps =&gt; 0.0 %

rum-ultra-mt, AMD64 (2x AMD Opteron 250 @ 2.4 GHz, PCIX 133MHz/64b)

-   2200 Mbps =&gt; 2.95 %
-   2100 Mbps =&gt; 0.24 % (12437 out of 5270484 packets lost)
-   2000 Mbps =&gt; 0.0038 % (192 out of 5019550 packets lost)
-   1900 Mbps =&gt; 0.0025 % (118 out of 4768588 packets lost)
-   1800 Mbps =&gt; 0.0001 % (4 out of 4517567 packets lost)
-   1700 Mbps =&gt; 0.0 %

rum-ultra, IA32 (2x Intel Xeon @ 2.4 GHz, noHT; PCIX 100MHz/64b)

-   1800 Mbps =&gt; 10.6 %
-   1700 Mbps =&gt; 4.61 %
-   1600 Mbps =&gt; 0.22 % (8679 out of 4015749 packets lost)
-   1500 Mbps =&gt; 0.0027 % (101 out of 3764762 packets lost)
-   1400 Mbps =&gt; 0.0008 % (28 out of 3513667 packets lost)

rum-ultra-mt, IA32 (2x Intel Xeon @ 2.4 GHz, noHT; PCIX 100MHz/64b)

-   1300 Mbps =&gt; 13.42 %
-   1200 Mbps =&gt; 5.0 %
-   1100 Mbps =&gt; 0.0021 % (58 out of 2760809 packets lost)
-   1000 Mbps =&gt; 0.0077 % (192 out of 2510003 packets lost)

#### Other packet sizes and MTUs

Tests over a network with standard ethernet MTU (i.e. 1500 B) show that fragmentation is quite expensive and we really need to use jumbo packets without fragmentation. From other tests which were focused on packet size, we found out the minimum packet size is around 6000 B. Smaller packets resulted in much greater packet loss. And the higher the packet size is the better.

#### Performance evaluation at EVL UIC

Complete graphical results can be found in [pdf](/Media:evl.pdf "wikilink").

Testbed configuration at EVL:

`                        AMD64 at EVL`
`        __________________________________________`
`       |                                          \`
`       V                                           \`
`   receiver / sender  ------------------------>  reflector`
`       ^                                           /`
`       |__________________________________________/`
`        nico9-10                                   nico10-10`
`2x AMD Opteron 246 (2 GHz)                 2x AMD Opteron 246 (2 GHz)`
`3 GB RAM                                   3 GB RAM`
`Chelsio in PCIX 133MHz/64-bit              Chelsio in PCIX 133MHz/64-bit`

rum-ultra, AMD64 at EVL (2x AMD Opteron 246 @ 2 GHz, PCIX 133MHz/64b)

-   1900 Mbps =&gt; 4.29 %
-   1800 Mbps =&gt; 1.84 %
-   1700 Mbps =&gt; 0.288 % (12199 out of 4265365 packets lost)
-   1600 Mbps =&gt; 0.143 % (5701 out of 4014598 packets lost)
-   1500 Mbps =&gt; 0.056 % (2090 out of 3764267 packets lost)
-   1400 Mbps =&gt; 0.050 % (1749 out of 3513166 packets lost)
-   1300 Mbps =&gt; 0.0115 % (372 out of 3262709 packets lost)

rum-ultra-mt, AMD64 at EVL (2x AMD Opteron 246 @ 2 GHz, PCIX 133MHz/64b)

-   2000 Mbps =&gt; 4.98 %
-   1900 Mbps =&gt; 2.58 %
-   1800 Mbps =&gt; 0.308 % (13809 out of 4513555 packets lost)
-   1700 Mbps =&gt; 0.032 % (1360 out of 4265939 packets lost)
-   1600 Mbps =&gt; 0.0113 % (453 out of 4014693 packets lost)
-   1500 Mbps =&gt; 0.0006 % (23 out of 3764608 packets lost)
-   1400 Mbps =&gt; 0.0004 % (14 out of 3513453 packets lost)
-   1300 Mbps =&gt; 0.0006 % (19 out of 3262774 packets lost)

Distributed Reflector / Active Element
--------------------------------------

### Performance evaluation using 1GE

Preliminary *forwarding performance* evaluation results of the distributed active element without explicit sending sychronization are available as [PDF](/Media:Perf-nrum-1GE.pdf "wikilink"). Because of parallelism, we have measured packet reordering too - the results are again available as [PDF (5.7MB)](http://sitola.fi.muni.cz/~hopet/rum/reorder-nrum-1GE.pdf).

### Performance evaluation using 10GE

Network setup for testing is described in [Networking\#NICs](/Networking#NICs "wikilink").

Optical Splitter
----------------

The optical splitter should serve in place of the reflector. It should provide far least latency and it should be also speed independent.

*There is however one principal problem:* how to make it work, when we have data flowing in both directions. Though the streams are uni-directional only, we have data flowing from/to all 3 sites. There are perhaps 2 possible solutions to this:

-   use separate unidirectional circuits
-   use the following setup: demultiplexer -&gt; splitter -&gt; multiplexer

Furthermore, we might face problems with splitting L2 signalling.

-   [Preliminary splitter experiment](/Preliminary_splitter_experiment "wikilink")
-   [Second splitter experiment](/Second_splitter_experiment "wikilink"): We have sucessfully tested splitter for duplicating the streams with Cisco 6505 a 2x Chelsio T110!

Use of Routers/Switches for Data Multiplication
-----------------------------------------------

It should be possible to use the following methods of traffic multiplications using switch or router:

-   port monitoring
-   multicast
-   broadcast
