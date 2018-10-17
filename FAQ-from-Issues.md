## Interesting Bits form Issues
(~collected by @c0dev0id, beat me if something is wrong 👍)

* Q: I upgraded luakit and nothing works!

  Luakit made a big jump from the 2012 version to the 2017 version. The configuration is not compatible in large parts. It's best to backup existing configuration and match it up with the new default configuration files.

  Another incompatible jump in terms of configuration might happen from the 2017 version to luakit 2.0 (not released yet).

  The git-head version is pretty stable most of the time and closest to the configuration that can be expected with version 2.0. 

* Q: The WebKitWebprocess spikes to 100% and stays there for a long time.

  Maybe webkit has issus with your graphics driver. Go to `:settings` and set `webview.hardware_acceleration_policy` to `never`

* Q: Luakit does not compile with lua 5.3.

  Lua 5.3 is very different to Lua 5.1. You can install both version along each other. Use Lua 5.1 / luajit to compile luakit.

* Q: Online Videos (youtube) are freezing and unresponsive.

  Add variable `LIBGL_DRI3_DISABLE=1` to your environment (via export/setenv) and try again.

* Q: Online Videos are not working at all.

  Webkit is using gstreamer plugins to play videos. Make sure you them installed.