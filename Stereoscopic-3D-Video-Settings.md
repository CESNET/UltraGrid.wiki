There are multiple options to capture/display **stereoscopic 3D**. Most straightforward is to use separate SDI for both left and right eye. Another possibility is to use both eyes packed in HDMI (see [here](http://www.keydigital.com/KnowledgeCenter_3DFeaturesHDMI1.4_wp.html)), which can be sometimes transmitted also 3D agnostic (eg. side-by-side packing). 

UltraGrid supports multiple modes and there are two options to capture (provided that you have separate cables) - using single or multiple cards. Of course those can be combined - eg. captured with DeckLink 4K and displayed with two cards.

## Table of Contents

   * [Using single 3D-aware card](#using-single-3d-aware-card)
   * [Temporarily altered 3D](#temporarily-altered-3d)
   * [Using multiple cards](#using-multiple-cards)
      * [Sending](#sending)
         * [Testcard](#testcard)
         * [DeckLink](#decklink)
         * [Other capture cards](#other-capture-cards)
      * [Receiving](#receiving)
         * [Using aggregate to display with multiple cards](#using-aggregate-to-display-with-multiple-cards)

## Using single 3D-aware card

This expects a card that is aware of 3D and has either multiple inputs (SDI) or properly packed stereoscopic HDMI. Currently supported cards are **DeckLink** only, eg. _8K Pro_. Usage:

```
# 8K Pro
uv -t decklink:3D:profile=1dfd <receiver_address>
uv -d decklink:3D:profile=1dfd
# 4K Extreme
uv -t decklink:3D <receiver_address>
uv -d decklink:3D
```

If using UltraGrid **newer** than 1.8.x, you don't need to specify `3D`<sup>**[1]**</sup> and neither `profile`<sup>**[2]**</sup>
   
```
uv -t decklink[:full-duplex] <receiver_address>
uv -d decklink
```

<sup>**[1]**</sup> provided that the signal identifies itself as 3D (see also [here](https://forum.blackmagicdesign.com/viewtopic.php?f=12&t=48486))

<sup>**[2]**</sup> for capture on 8K pro, the 1-subdevice-full-hd profile still needs to be enabled for autocofiguration to work, it can be done in _Desktop Video Setup_: ☰ → \<selected\_card\> → Connetors → "SDI 1 & 2 In, SDI 3 & 4 Out"


If using **HDMI** output, also packing can be specified:

```
uv -d decklink:3D:HDMI3DPacking=SideBySideHalfLineByLine
uv -d decklink:fullhelp # to see full list of packings
```

## Temporarily altered 3D

In this mode left and right eye alter temporarily as described by [here](https://ffmpeg.org/doxygen/7.0/group__lavu__video__stereo3d.html#gga12fe9672eeaeb8980960faa96d2fcee6aa23e3e6b40107100e62fa16ea536aa07):
```
 frame0   frame1   frame2   ...
LLLLLLLL RRRRRRRR LLLLLLLL
LLLLLLLL RRRRRRRR LLLLLLLL
LLLLLLLL RRRRRRRR LLLLLLLL
...      ...      ...
```

This mode can be used by UltraGrid in following way:
```
sender$ uv -F temporal_3d -t <vcapture> -c <compression> <receiver>
receiver$ uv -p temporal_3d -d <display> <sender>
```
(so _temporal\_3d_ on both ends, on sender as a capture-filter, on the receiver as a video postprocessor)

Notes:
1. it is random whether first is acquired left or right eye; so it must be tweaked either on device or by restarting UG
2. once started, the order (left-right) of the frames should be preserved
3. in case of insufficient performance, an option `:nodelay` may be used for the _receiver_ video postprocess (so `-p temporal_3d:nodelay`)

Basically using _temporal\_3d_ preprocess+postprocess solves 2 things:

1. _inter-frame_ compression codecs: both eyes have its own compression context
2. frame order: once left-right order is set, it won't change during the transmission eg. due lost frame in network transmission

## Using multiple cards

### Sending

#### Testcard

Testcard can be used in aggregate mode to send the 3D signal, eg.:

`uv -t aggregate -t testcard:size=1920x1080:fps=24 -t testcard:1920x1080:fps24 <recv>`

#### DeckLink

DeckLink driver is special because it can handle multiple independent cards (but of same type) in a 3D, examples:
    
    uv -t decklink:<card_indices>:<mode>:<pixel_format> -m 8500 <receiverIP> # (all values can be obtained with '-t decklink:help')
    # eg.:
    uv -t decklink:0,1:6:UYVY -m 8500 <receiverIP>

#### Other capture cards

If none DeckLink is not available, you can use _aggregate_ pseudocapture as already mentioned in the section for [testcard](#testcard).
Basically you'll let pick the signal from multiple sources and put it together. It is almost necessary for the sources to have the same signal. Example:

`uv -t aggregate -t aja:device=0 -t aja:device=1`

### Receiving

Receiving is mostly analogous to sending/capture, possible modes are:

-   side by side video - SDL/GL
    
    `uv -M 3D -d sdl/gl`
    
    **Note:** It is recommended to use SDL for Linux and GL display on Mac X OS, because these 2 combinations can span across all displays (which is perhaps needed - left display left eye, right display right). On Mac, click to uv-&gt;Preferences and select 'Use Extended Desktop' option. Then, you can press 'f' to toggle fullscreen (both systems). On Linux, you should have properly set Xinerama (in many cases, it shouldn't require any action from you).

-   dual-head HW - DeckLink Quad or 2x Intensity HDMI
    
    `uv -d decklink:0,1 -M 3D <senderIP>`
    
    (supposing 0 and 1 are indices of Quad's output ports or Intensities' indices)

-   dual-head HW - DeckLink HD Extreme 3D
    
    `uv -d decklink:0:3D -M 3D <senderIP`
    
    (0 is index of DeckLink HD Extreme 3D card)

-   interlaced scanline video using GL (scaling is not currently supported). SDL (or another device) should be analogous:
    
    `uv -d gl -M 3D -p 3d-interlaced`

#### Using aggregate to display with multiple cards

Same usage as above [for capture](#other-capture-cards).