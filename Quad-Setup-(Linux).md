This page describes how to install Quad DSI/i card drivers for Linux operating systems. Note that only capture is currently supported.

Although we tested only Linsys Quad, other boards can also work (load appropriate module instead of sdiqie then).

-   Compile quad driver

` cd quad/`

` make`

` make install # as root`

-   Set privileges for all uses for the installed devices (You may skip this step if you are going to use UltraGrid only as root user)
    -   create `/etc/udev/rules.d/master.rules`
    -   add rules for the devices

` KERNEL=="sdivideo[rt]x[0-9]*",NAME="%k",MODE="0666",OPTIONS="last_rule"`

` KERNEL=="sdiaudio[rt]x[0-9]*",NAME="%k",MODE="0666",OPTIONS="last_rule"`

-   Load the required kernel modules

` modprobe dvbm`

` modprobe sdim`

` modprobe sdiqie`

` modprobe sdivideo`

` modprobe sdiaudio`

-   You may check whether the modules are loaded using `lsmod` and `dmesg`

<!-- -->

-   Update `udev` to be sure the changes are applied

` udevadm trigger`

-   Check whether devices `/dev/sdivideorx[0-3]` and `/dev/sdiaudiorx[0-3]` are present in the `/dev/` directory

` ls /dev`

-   Set up your card (If you are going to use Ultragrid with 4K, run the commands below also for devices `/dev/sdivideorx[1-3]`)
    -   Set the video pixel mode (0 corrensponds to uyvy 8-bit mode)
    -   Change buffersize to 1920\*1080\*2=4147200 (corresponds to the uyvy 8-bit mode; for other modes and formats run ultragrid without setting buffer and you will be prompted to do so with the appropriate buffer size)

`   # run after every reboot`

`   sdivideocfg -m 0 /dev/sdivideorx0 # as root`

`   sdivideocfg -s 4147200 /dev/sdivideorx0 # as root; buffer size depends on the used format and pixel mode`
