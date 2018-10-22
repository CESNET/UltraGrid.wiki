# Syphon
## Server

**[Syphon](http://syphon.v002.info/)** support is added to UltraGrid OpenGL display. You can run it with following command:

`uv -d gl:syphon`

Alternatively, you can specify server name (instead of default *UltraGrid*):

`uv -d gl:syphon=<another_name>`

## Client
Syphon clinet can be simply run as a normal capturer:

 `uv -t syphon -c <compression> <receiver_addr>`

# Spout
Currently there is only **[Spout](http://spout.zeal.co/)** server support.
## Server
Use following command to create Spout sender:

`uv -d gl:spout`

Similarly to Syphon, you can specify server name:

`uv -d gl:spout=<name>`