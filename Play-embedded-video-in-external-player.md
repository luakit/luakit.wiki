# Play Embedded Video in External Player

The following snippet (which you can add to `userconf.lua`) shows an example binding to launch [mpv](https://mpv.io/) to find a video via [youtube-dl](https://ytdl-org.github.io/youtube-dl/index.html), then watch it:

```
local modes = require("modes")
local video_cmd_fmt = "mpv --ytdl '%s'"
modes.add_binds("ex-follow", {
  { "m", "Hint all links and open the video behind that link externally with MPV.",
      function (w)
          w:set_mode("follow", {
              prompt = "open with MPV", selector = "uri", evaluator = "uri",
              func = function (uri)
                  assert(type(uri) == "string")
                  luakit.spawn(string.format(video_cmd_fmt, uri))
                  w:notify("Launched MPV")
              end
          })
      end },
  { "M", "Open the video on the current page externally with MPV.",
      function (w)
        local uri = string.gsub(w.view.uri or "", " ", "%%20")
        luakit.spawn(string.format(video_cmd_fmt, uri))
        w:notify("Launched MPV")
      end },
})
```

This binding will map <kbd>;m</kbd> show link hints, then play the video at the selected hint with MPV, and it will map <kbd>;M</kbd> to play the video on the current page with MPV. You will need `mpv` and `youtube-dl` installed.

If you'd prefer to use [Celluloid](https://celluloid-player.github.io/) (formerly GNOME-MPV), replace the `video_cmd_fmt` string with this:

```
local video_cmd_fmt = "gnome-mpv --mpv-options='--ytdl' '%s'"
```