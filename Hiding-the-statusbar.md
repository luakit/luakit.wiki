# Hiding the Statusbar

The status bar is great, but most of the time it just takes up space. So first of all, here is a simple bind to toggle its 

```lua
key({},          "t",           function (w)
    if true == w.sbar.hidden then
        w.sbar.ebox:show() w.sbar.hidden = false
    else
        w.sbar.ebox:hide() w.sbar.hidden = true
    end
end),
```

As a bonus, I automatically show the bar whenever a page starts loading, and hide it when it finishes. This takes place in the `update_progress` function, in `config/window.lua`, like so:

```lua
    if not view:loading() or p == 1 then
        loaded:hide()
        w.sbar.ebox:hide()
        w.sbar.hidden = true
    else
        w.sbar.ebox:show()
        w.sbar.hidden = false
        loaded:show()
        ...
```

The only thing really important on the statusbar, for me, is the scroll indicator. So I moved it to the window title. See [[Scroll Indicator in Window Title]].

If you like to see the url of a link when you have your mouse on, you can make the status bar appear just when you hover a link. In the `config/webview.lua`, change your `link_hover_display` function by:

```lua
    link_hover_display = function (view, w)
        view:add_signal("link-hover", function (v, link)
            if w:is_current(v) and link then
                w:update_uri(v, nil, link)
            end
            w.sbar.ebox:show()
            w.sbar.hidden = false
        end)
        view:add_signal("link-unhover", function (v)
            if w:is_current(v) then
                w:update_uri(v)
            end
            w.sbar.ebox:hide()
            w.sbar.hidden = true
        end)
    end,
```
