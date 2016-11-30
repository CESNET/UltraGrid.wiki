
**Note:** This setup aplies only for UltraGrid versions less than 1.1-rc3. With 1.1-rc3 and latter this is not needed - UG builds needed SPEEX modules by itself.

If you intend to send a audio captured by CoreAudio you should consider compiling also SPEEX module in order to resample audio (CoreAudio doesn't do it automatically). Otherwise, you won't need it.

To compile SPEEX, follow these steps:

-   enter directory with SPEEX

`cd speex-1.2rc1`

-   compile it (note that it has to be **32-bit**)

`CFLAGS='-arch i386' ./configure && make`

(you don't have to install it)
