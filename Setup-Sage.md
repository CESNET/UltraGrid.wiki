Setup SAGE
----------

If you have a working version of SAGE client already present on your computer, you can link it with Ultragrid upon configuration. Otherwise you can download and compile it using the manual below.

### Configuring UltraGrid with SAGE suppport

You can configure UltraGrid to use SAGE client library by adding the parameter `--with-sage=`<path> to the configuration script of ultragrid:

`./configure --with-sage=/home/sageuser/sage3.0`

### Compiling SAGE client

To compile a SAGE client, download it from \[here\] and save it to the UltraGrid root directory (i.r. the one containing folders `ultragrid`, `FastDXT`, `portaudio` and so on).

**Note:** Since UltraGrid has the name pre-set statcially, make sure the directory you created is named "`sage3.0`". Other option is to use --with-sage=

<DIR>
parameter, as in above example.

Enter the directory and compile SAGE library.

`cd sage3.0`
`make`

Running
-------

To be able to use the SAGE display, you need to run from a directory, where is placed SAGE application configuration file. The configuration file must be named "`ultragrid.conf`".
