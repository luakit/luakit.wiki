***
# **_This wiki is currently out of date! (Issue #372)_**
***

## Description

Variables that represent the different X window clipboards. There are 3 forms:

- primary - it is what most traditional X window programs use
- secondary - the secondary selection
- clipboard - the clipboard (it is what most program use for Ctrl+C/Ctrl+X/Ctrl+V operations)

## Examples

Getting text:
```lua
text = luakit.selection.primary
text = luakit.selection.secondary
text = luakit.selection.clipboard
```

Setting text:
```lua
luakit.selection.primary = "123"
luakit.selection.secondary = "123"
luakit.selection.clipboard = "123"
```

Emptying selections:
```lua
luakit.selection.primary = nil
luakit.selection.secondary = nil
luakit.selection.clipboard = nil
```

## Adding Control-C as copy
Add this to `~/.config/luakit/binds.lua`, to the `add_binds("normal", {`, of course. Note that it is already taken by "Stop loading the current tab". (personally, renamed it Control-s)

    key({"Control"}, "c", "Copy (as-in control-c control-v)",
        function (w) luakit.selection.clipboard = luakit.selection.primary end),
