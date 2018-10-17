## Interesting Bits form Issues

* Symptom: The WebKitWebprocess spikes to 100% and stays there for a long time.

  Maybe webkit has issus with your graphics driver. Go to `:settings` and set `webview.hardware_acceleration_policy` to `never`

* Symtom: Luakit does not compile with lua 5.3.

  Lua 5.3 is very different to Lua 5.1. You can install both version along each other. Use Lua 5.1 / luajit to compile luakit.

* Online Videos (youtube) are freezing and unresponsive.

  Add variable `LIBGL_DRI3_DISABLE=1` to your environment (via export/setenv) and try again.

* Online Videos are not working at all.

  Webkit is using gstreamer plugins to play videos. Make sure you them installed.