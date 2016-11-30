-   **Machine setup**
    -   are large enough receiving buffers available?
    -   are jumbos set on the interface
        `ifconfig `*`eth_n`*` | fgrep MTU`
    -   is processor affinity set for each UltraGrid thread
        `taskset -pc `*`proc_n`*` `*`pid_n`* (Linux)
    -   are capture card and network interface card in appropriate PCIe (or PCI-X) slots?
    -   are PCIe lanes assigned appropriately (MacOS X)?

<!-- -->

-   **Network setup**
    -   are jumbos enabled along the whole path?
        Works for both Linux and MacOS X: `ping -M do -s 8500 `*`target_ip`*

<!-- -->

-   **Need more help?**
    -   ... contact the development team: <ultragrid-dev@lindir.ics.muni.cz>
