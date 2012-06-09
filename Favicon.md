This configuartion and javascript makes luakit use the favicon of the currently opened page as its window icon. It requires "split configs" introduced in [this](http://github.com/mason-larobina/luakit/commit/09df3581d8db1108971e6f97dd1ac08f04be10f3) commit. Favicons are cached in `~/.cache/luakit/favicon`, which is automatically created by wget if it does not exist.

## Javascript

Store this in `~/.local/share/luakit/scripts/favicon-url.js`. A recent bug made luakit look for it at `~/.config/luakit/scripts/` instead, but this was fixed in [this](http://github.com/mason-larobina/luakit/commit/52b096b0289d4e65df592fcaed1930569dfb1e33) commit.

```javascript
favicon = document.evaluate(
  '//link[(@rel="icon") or (@rel="shortcut icon")]/@href',
  document, null, XPathResult.STRING_TYPE, null
).stringValue || '/favicon.ico';
```

## Configuration diffs

```diff
--- luakit/config/webview.lua    2010-08-25 14:06:06.000000000 -0400
+++ webview.lua    2010-08-25 14:04:25.000000000 -0400
@@ -160,6 +161,42 @@
         if luakit.verbose then print("Requesting: "..uri) end
         -- Return false to cancel the request.
     end)
+
+    -- cache the page favicon to be used as window icon
+    icons = icons or setmetatable({}, { __mode = "k" })
+    view:add_signal("load-status", function(v, status)
+        if status == "finished" then
+            local favicon_url = 
+                webview.methods.eval_js_from_file(v, w,
+                lousy.util.find_data("scripts/favicon-url.js"))))
+            favicon_url = require("socket.url").absolute(v.uri, favicon_url)
+
+            -- use wget to download and cache the favicon, and look for its path
+            local _, _, wget_output = luakit.spawn_sync(string.format(
+                "wget --timestamping --force-directories --protocol-directories"..
+                    " --directory-prefix=%q %q",
+                 luakit.cache_dir.."/favicon", favicon_url))
+
+            -- the second-to-last line may contain the path wrapped in ` '
+            local lines = lousy.util.string.split(wget_output, "\n")
+            local path_line = lines[#lines - 2]
+            local favicon_path = string.match(path_line, "`([^']+)'")
+
+            -- store the icon in a table
+            if favicon_path then
+                icons[v] = favicon_path
+            end
+        end
+
+        -- use the current webview's icon for the window
+        if w:is_current(v) then
+            w:update_win_icon(v)
+        end
+    end)
 end

 -- These methods are present when you index a window instance and no window
```

```diff
--- luakit/config/window.lua    2010-08-25 14:06:06.000000000 -0400
+++ window.lua    2010-08-25 04:50:21.000000000 -0400
@@ -120,6 +120,7 @@
         w:update_uri(view)
         w:update_progress(view)
         w:update_tab_labels(idx)
+        w:update_win_icon(view)
     end)

     w.win:add_signal("destroy", function ()
@@ -625,6 +626,11 @@
         }) do wi.font = v end
     end,

+    update_win_icon = function (w, view)
+        if icons[view] then
+            w.win.icon = icons[view]
+        end
+    end
 }

 -- Ordered list of class index functions. Other classes (E.g. webview) are able
```