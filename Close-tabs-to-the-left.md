***
# **_This wiki is currently out of date! (Issue #372)_**
***

By default, "D" quits luakit without saving the session. You can replace this with a different feature - closing the current tab (or a count of tabs) going to the left - with the following changes to binds.lua:

Find and comment out the following:

```
    buf("^D$",  "Quit and don't save the session.",
        function (w) w:close_win() end),
```

Then find the following:

```
    key({}, "d", "Close current tab (or `[count]` tabs).",
        function (w, m) for i=1,m.count do w:close_tab() end end, {count=1}),
```

And replace it with:

```
    key({}, "d", "Close current tab (or `[count]` tabs) going right.",
        function (w, m) for i=1,m.count do w:close_tab() end end, {count=1}),

    key({"Shift"}, "D", "Close current tab (or `[count]` tabs) going left.",
        function (w, m)
            if m.count >= 1 then
                for i=1,m.count do
                    local tab_not_last = (w.tabs:current() < w.tabs:count())
                    w:close_tab()
                    if w.tabs:current() > 1 and tab_not_last then
                        w:prev_tab()
                    end
                end
            end
        end, {count=1}),
```

It works well, though isn't a perfect solution: after closing one or more tabs, for a split-second you can sometimes see the tab focus jumping to the right before immediately jumping to the left. (This happens so fast that it doesn't affect which page is shown. It happens because luakit updates the display after w:close_tab() closes the tab and goes right, but before w:prev_tab() goes left, after which the display is updated again.)

If you're coming from another program and you're used to "D" doing something like this rather than exiting, then this little change could perhaps save you some frustration.