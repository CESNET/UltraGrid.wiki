You can extend maximal network buffer sizes by doing following steps:

-   Add the following text to file `/etc/sysctl.conf`:

````
# Extended network buffers for UltraGrid
net.core.wmem_max = 8388608
net.core.rmem_max = 72990720   # for uncompressed 8K
````

-   After the file is edited, run `sudo sysctl -p` to apply the changes

**Note:** The above values are recommended for _8K_ uncompressed video. For lower resolution video it can be proportionally lower.