***
# **_This wiki is currently out of date! (Issue #372)_**
***

[Русскоязычная версия](Scroll indicator in Window Title (ru\))
# Scroll Indicator in Window Title

I usually work with the statusbar hidden (see [[Hiding the Statusbar]]), but I still want to see the scroll indicator. So I moved it to the window title.

This happens in the update\_scroll function, in config/window.lua, right after calling ```scroll:show()```:

```lua
    scroll:show()
    
    local title = w.view.title
    local uri = w.view.uri
    w.win.title = w.sbar.r.scroll.text .. " - " .. (title or "luakit") .. " - " .. (uri or "about:blank")
```