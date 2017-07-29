***
# **_This wiki is currently out of date! (Issue #372)_**
***

[Русскоязычная версия](Frequently Asked Questions \(ru\))
## Downloads

### How do I change the default download location?

In your `rc.lua` after `require "downloads"` add (or modify) the following:

```lua
downloads.default_dir = os.getenv("HOME") .. "/downloads"
```

### How do I make all downloads save to my default download location without asking?

In your `rc.lua` after `require "downloads"` add (or modify) the following:

```lua
downloads.add_signal("download-location", function (uri, file)
    if not file or file == "" then
        file = (string.match(uri, "/([^/]+)$")
            or string.match(uri, "^%w+://(.+)")
            or string.gsub(uri, "/", "_")
            or "untitled")
    end
    return downloads.default_dir .. "/" .. file
end)
```

## Behaviour

### How do I stop some links opening in new windows?

Add your own `"new-window-decision"` webview signal handler which always opens
links in new tabs.

In your `rc.lua` after `require "webview"` add (or modify) the following:

```lua
webview.init_funcs.window_decision = function (view, w)
    view:add_signal("new-window-decision", function (v, uri, reason)
        w:new_tab(uri)
        return true
    end)
end
```

### How do I copy text with Control-C?

Add this to `~/.config/luakit/binds.lua`, to the `add_binds("normal", {` section.
Note that `Ctrl-C` is already bound to "Stop loading the current tab";
you will need to remove or re-bind that.

```lua
key({"Control"}, "c", "Copy (as-in control-c control-v)",
	function (w) luakit.selection.clipboard = luakit.selection.primary end),
```

### How do I open certain schemes in other applications?

To open particular schemes in other applications, use the
`navigation-request` webview signal. The generic boilerplate for
attaching to this signal is shown here:

```lua
webview.add_signal("init", function (view)
    view:add_signal("navigation-request", function (v, uri)
		--- Check URI and open program here
    end)
end)
```
Replace the inner comment with code that checks the URI and, if it
matches the right scheme, opens your external program. If it matches, it
is important to return `false` from the signal handler: this prevents
luakit from navigating to the link while your program opens.

Here are some examples:

#### Opening `mailto:` links using GMail

```lua
if string.match(string.lower(uri), "^mailto:") then
	local mailto = "https://mail.google.com/mail/?extsrc=mailto&url=%s"
	w:new_tab(string.format(mailto, uri))
	return false
end
```
#### Opening `mailto:` links using Mutt in `urxvt`

```lua
if string.match(string.lower(uri), "^mailto:") then
	luakit.spawn(string.format("%s %q", "urxvt -title mutt -e mutt", uri))
	return false
end
```

#### Opening `magnet:` links with Deluge

```lua
if string.match(string.lower(uri), "^magnet:") then
	luakit.spawn(string.format("%s %q", "deluge-gtk", uri))
	return false
end
```
#### Opening `magnet:` links with rTorrent

```lua
if string.match(string.lower(uri), "^magnet:") then
	luakit.spawn(string.format("%s %q", "mktor", uri))
	return false
end
```

## Styling

A number of page styling tweaks can be made by adding additional page initialization functions. These are placed in the `rc.lua` file. They must be after `require "webview"`, but before the block where the window or tab creation call is made. This happens near the end of the file, right after the comment `End user script loading`. This means that you *cannot* just add these functions to the end of the file, if you do so they will not be executed.

### I'm using a dark theme how do I stop the white flash during the loading of a page?

This is easily done by setting the `webview.transparent` property so that the
GTK window background style of your current theme will show through.

```lua
webview.init_funcs.set_win_trans = function (view, w)
    view.transparent = true
end
```

### How do I change the default zoom level?

The following init function will set the zoom level property to 1.5 for a 50% zoom.

```lua
webview.init_funcs.set_default_zoom = function (view, w)
  view.full_content_zoom = true -- optional
  view.zoom_level = 1.5 -- a 50% zoom
end
```

### How do I set a custom `about:blank` page?

You can do this easily by watching the `"navigation-request"` webview signal
for navigation to specific addresses (in this case `"about:blank"`).

```lua
webview.init_funcs.set_dark_about_blank = function (view, w)
    view:add_signal("navigation-request", function (_, uri)
        if uri == "about:blank" then
            view:load_string("<html><body bgcolor='#000000'></body></html>", "about:blank")
            return true
        end
    end)
end
```

<!--
vim: et:sw=4:ts=8:sts=4:tw=79
-->