You can extend maximal network buffer sizes by doing following steps:

-   Add the following text to file `/etc/sysctl.conf`:

`# Extended network buffers for UltraGrid`

`net.core.wmem_max = 8388608`

`net.core.wmem_default = 8388608`

`net.core.rmem_max = 19123840`

`net.core.rmem_default = 19123840`

-   After the file is edited, run `sysctl -p` to apply the changes
