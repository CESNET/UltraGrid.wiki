AJA
---

Kernel module must have been built before running this command:

`cd `<NTV2_ROOT>`/ntv2projects/linuxdriver`

`make`

After driver is built for current kernel, run:

<NTV2_ROOT>`/bin/loadOEM2K # inserts module and creates devices in /dev`

DVS
---

Build the driver for current kernel by command:

`cd `<DVS_DIRECTORY>`/sdk4.3.5.8/linux-x86_64/driver/`

`./driver_create`

Then, simply run in the same directory:

`./driver_load`
