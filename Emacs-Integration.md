***
# **_This wiki is currently out of date! (Issue #372)_**
***

## Luakit as the default browser in Emacs

To use luakit as the default browser when following Web links, just customize `browse-url-browser-function` to use `browse-url-generic`. Set `browse-url-generic-program` to `luakit`.

## org-mode integration

For those who want to quickly capture information about the page they're currently browsing using [org-mode](http://orgmode.org), first add a custom capture template, which might look like...

```
(setq org-capture-templates
    '((...your other templates...
      )
      ("u" "uri" entry
          (file+headline my/remember-data-file "Some Default Headline for captures")
          "*** %^{Title}\n\n    Source: %u, %c\n    %i")))
```

When that's done, you need to load org-protocol. Add to your .emacs:

    (require 'org-protocol)

Then, save `org.lua` to your luakit config directory and require it in your `rc.lua`.

`org_protocol_store_link` will store the uri and title of the currently visited page.
`org_protocol_capture` will insert the uri, title, and current X selection into an org-capture template.

```lua
------------------------------------------------------------
-- org.lua: Emacs org-mode integration for luakit
------------------------------------------------------------

function org_protocol_store_link (w)
   local cmd = 'emacsclient'
   local title = w.view.title or "" 
   local uri = w.view.uri or "" 
   local args = '\"org-protocol://store-link://' ..
                luakit.uri_encode(uri) ..
                '/' ..
                luakit.uri_encode(title) ..
                '\"'
   luakit.spawn(string.format("%s %s", cmd, args))
end

function org_protocol_capture (w)
   local cmd = 'emacsclient'
   local sel = luakit.selection.primary or "" 
   local title = w.view.title or "" 
   local uri = w.view.uri or "" 
   local args = '-n ' ..
                '\"org-protocol://capture://' ..
                luakit.uri_encode(uri) ..
                '/' ..
                luakit.uri_encode(title) ..
                '/' ..
                luakit.uri_encode(sel) ..
                '\"'
   luakit.spawn(string.format("%s %s", cmd, args))
end

----------------------------------------------------------
```

Finally, bind these functions to keys in your `binds.lua`:

```lua
add_binds("normal", {
    ...
    buf("^es$",          function (w) org_protocol_store_link(w) end),
    buf("^ec$",          function (w) org_protocol_capture(w) end),
    ...
}

add_cmds({
    ...
    cmd("orgs[tring]",          function (w) org_protocol_store_link(w) end),
    cmd("orgc[apture]",          function (w) org_protocol_capture(w) end),
    cmd("os",          function (w) org_protocol_store_link(w) end),
    cmd("oc",          function (w) org_protocol_capture(w) end),
    ...
})
```

## Todo

Add support for capturing the link under the mouse, follow/hints support.