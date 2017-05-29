For UltraGrid to run smoothly, you need to extend the network buffers. To do this, open the file `/etc/sysctl.conf` with any text editor and the text to it (or modify the current entry, if the values are already present in the file):

`# Extended network buffers for UltraGrid`

`kern.ipc.maxsockbuf=23777280`

`net.inet.udp.recvspace=5944320`

If you are running Snow Leopard or later, you must also extend the mbuf pool size by executing (via `terminal`):

`sudo nvram boot-args="ncl=131072" # for OS X 10.6`

`sudo nvram boot-args="ncl=262144" # for OS X 10.7 and newer`

If you are running Sierra, it is necessary to boot into the macOS Recovery to extend the mbuf pool size. To do so, please follow [About macOS Recovery](https://support.apple.com/en-us/HT201314). In the Recovery mode launch Terminal from the Utilities menu in the menu bar and execute the following command:

`nvram boot-args="ncl=262144"`

You must restart your computer for the changes to take effect:

`shutdown -r now`

**Note:** Given network buffer sizes are suitable for uncompressed HD video. Use bigger values if you need bigger resolution like uncompressed 4K (~20 MB would be fine in that case).
