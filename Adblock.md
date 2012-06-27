To solve the problem of blocking unwanted content, you can use project [adblock.css](http://code.google.com/p/adblock/).

## Requirements

[Subversion](http://subversion.apache.org/) (optionally)
Important! Before use, read [this](http://luakit.org/issues/137)

## Installation

Run the following command in your terminal:
    `cd ~/.local/share/luakit/ && svn checkout http://adblock.googlecode.com/svn/trunk/ adblock-read-only`

Open the `~/.config/luakit/globals.lua` in any text editor and find list "domain_props". Add the path to the css-file in the block with the "all" key, to apply it to all sites:

```lua
    ["all"] = {
        ...
        ["user-stylesheet-uri"]     = "file://"..luakit.data_dir.."/adblock-read-only/adblock.css",
    }, 
```