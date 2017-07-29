***
# **_This wiki is currently out of date! (Issue #372)_**
***

## Logging

This now handled by luakit out of the box.
Currently by maintaining an sqlite database, earlier by writing to a textfile
(see [this](https://github.com/mason-larobina/luakit/commit/1f87e07799e6b9876af1ea2a912d258710cc5708#lib/history.lua) commit)

## Loading a page from history

Todo: some uzbl/dmenu-vertical-like method that allows to find a page with minimal input (like dmenu xmms-style searching - aka token matching), built in luakit, using the menu widget.

For now, you can use one of these scripts to actually invoke dmenu and select an entry that way, uzbl-style.

First add the key binding in binds.lua (sorry, couldn't come out with anything better than "gl"):

```lua
    -- Browsing history
    buf("^gl$", function (w) w:browse_hist() end),
```

## option 1: For plaintext history file (deprecated)

Note: For this to work you need to put the dmenu executable (compiled with the vertical layout patch) in your `~/.local/share/luakit/scripts` directory:

```lua
webview.methods.browse_hist = function( view, w )
    local scripts_dir = luakit.data_dir .. "/scripts" 
    local hist_file = luakit.data_dir .. "/history" 
    local fh = io.popen( scripts_dir .. "/dmenu -xs -l 10 < " .. hist_file , "r" )
    local selection = fh:read( "*a" )
    fh:close()
    if selection ~= "" then w:navigate( selection ) end
end,
```

## option 2: For current sqlite3 based history database

Note: assumes your dmenu is reachable through $PATH and uses -t for token matching.

```lua
webview.methods.browse_hist_dmenu = function( view, w )
    local scripts_dir = luakit.data_dir .. "/scripts" 
    local hist_file = luakit.data_dir .. "/history.db" 
    local query = "select uri, title, datetime(last_visit,'unixepoch') from history order by last_visit DESC;" 
    local dmenu = "dmenu -t -l 10" 
    -- AFAIK, luakit will urlencode spaces in uri's so this crude cut call should work fine.
    local fh = io.popen( "sh -c \"echo \\\"" .. query .. "\\\" | sqlite3 " .. hist_file .. " | sed 's#|#  #' | " .. dmenu .. " | cut -d' ' -f1\"" , "r" )
    local selection = fh:read( "*a" )
    fh:close()
    if selection ~= "" then w:navigate( selection ) end
end
```