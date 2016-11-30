Check the MSI interrupts:

` lspci -vv | fgrep -A 50 Myri | egrep '(MSI)'`

Look for the output

` Subsystem: MYRICOM Inc. 10G-PCIE-8A (MSI-X firmware)`

` Capabilities: [44] MSI: Enable+ Count=1/1 Maskable- 64bit+`
