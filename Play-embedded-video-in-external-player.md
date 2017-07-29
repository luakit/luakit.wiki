***
# **_This wiki is currently out of date! (Issue #372)_**
***

# Play Embedded Video in External Player

Add the following bind to config/binds.lua:

    key({}, "v", function (w) 
        local view = w.view
        local uri = view.hovered_uri or view.uri
        if uri then
            luakit.spawn(string.format("urxvt -e cclive --stream best --filename-format '%%t.%%s' "
                .. "--output-dir %q --exec='mplayer \"%%f\"' %q", os.getenv("HOME") .."/downloads", uri))
            -- Alternatively, use mpv.
            -- luakit.spawn(string.format("mpv --geometry=1366x768 %s", uri))
        end 
    end),

This assumes you are using urxvt as a terminal, cclive to download videos and mplayer to play them, but should be pretty easy to adjust for other tools. 

Hold your mouse over a youtube link and press 'v' to open a new terminal which shows the download progressing. It will try to download the video in best available quality and save the file to your $HOME/downloads directory. When download is complete it will close the terminal and start playing the video.

One of the benefits of using cclive is that once the video is downloaded, pressing 'v' again will simply play the movie, without downloading it again.

The commented-out part uses `mpv`, an advantage there is that it uses the actual stream, showing the video immediately. `--fullscreen` should make it fullscreen, you might want to change the geometry.(i couldnt find a `--maximize`)