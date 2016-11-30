For SW display (SDL/OpenGL) users:

To prevent tearing, you may need to enable waiting for vertical synchronization for your card. UltraGrid OpenGL driver enables sync on VBlank by default. However, driver may refuse to set this setting, in this case, try to use compositing manager (below).

Global configuration
--------------------

This can be done using your graphic card's configuration utility (`nvidia-settings` for NVidia `amdcccle` for AMD):

### NVidia

OpenGL
*X Screen 0 -&gt; OpenGL Settings -&gt; Sync to VBlank* -&gt; **on**

SDL
*X Screen 0 -&gt; X Server XVideo Settings -&gt; Sync to VBlank* -&gt; **on**

**Note:** If you have the option switched on but you can still see tearing, try to switch it on and then off.

### AMD

OpenGL
*3D -&gt; More Settings -&gt; Wait for vertical refresh* -&gt; **Always On**

SDL
*Display Options -&gt; Tear Free* -&gt; **Enable Tear Free Desktop to reduce tearing**

Using compositing manager
-------------------------

If tearing still remains, [this](http://steamcommunity.com/app/234650/discussions/0/540744935351966611/) (or [here](http://klein.moe/how-to-fix-tearing-of-nvidia-graphics-on-linux/)) may also help - simply run **compton** composition manager + **openbox** with this parameters:

`compton -b --backend glx --vsync opengl-swc`
