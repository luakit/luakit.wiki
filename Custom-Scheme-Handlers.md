## `mailto:`

### Using Gmail

    webview.init_funcs.mailto_hook = function (view, w)
        view:add_signal("navigation-request", function (v, uri)
            if string.match(string.lower(uri), "^mailto:") then
                local mailto = "https://mail.google.com/mail/?extsrc=mailto&url=%s"
                w:new_tab(string.format(mailto, uri))
                return false
            end
        end)
    end

### Using mutt

    webview.init_funcs.mailto_hook = function (view, w)
        view:add_signal("navigation-request", function (v, uri)
            if string.match(string.lower(uri), "^mailto:") then
                luakit.spawn(string.format("%s %q", "urxvt -title mutt -e mutt", uri))
                return false
            end
        end)
    end

## `magnet:`

### Open with Deluge

    webview.init_funcs.magnet_hook = function (view, w)
        view:add_signal("navigation-request", function (v, uri)
            if string.match(string.lower(uri), "^magnet:") then
                luakit.spawn(string.format("%s %q", "deluge-gtk", uri))
                return false
            end
        end)
    end

### Open with rTorrent

    webview.init_funcs.magnet_hook = function (view, w)
        view:add_signal("navigation-request", function (v, uri)
            if string.match(string.lower(uri), "^magnet:") then
                luakit.spawn(string.format("%s %q", "mktor", uri))
                return false
            end
        end)
    end

<!--
vim: et:sw=4:ts=8:sts=4:tw=79
-->
