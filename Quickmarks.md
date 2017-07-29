***
# **_This wiki is currently out of date! (Issue #372)_**
***

Quickmarks
==========================

Luakit provides an implementation of quickmarks similar to that of
[vimperator's](http://vimperator.org/help/vimperator/marks.xhtml#quickmarks).
Quickmarks allow you to jump between defined urls
using simple shortcuts.

Adding a new quickmark[¶](#Adding-a-new-quickmark)
--------------------------------------------------

You can mark any url by pressing `M{a-zA-Z0-9}`. This will save the url
of the current page, creating a new shortcut or overwriting an existing
one.

Every quickmark mapping is saved in `$XDG_DATA_HOME/luakit/quickmarks`
(default: `$HOME/.local/share`) and works across multiple luakit
instances.

Jumping to a marked url[¶](#Jumping-to-a-marked-url)
----------------------------------------------------

After adding a quickmark, you can open it in the current window with
`go{a-zA-Z0-9}`, or in a new tab with `gn{a-zA-Z0-9}`. List all
quickmarks with `:qmarks`.

Quickmarking commands[¶](#Quickmarking-commands)
------------------------------------------------

-   `:qmark`, `:qma`  
     Mark a URL with a letter for quick access.   
     The following command marks the URL `http://google.com/` with the
    mark `G`.  
    `:qmark G http://google.com/`  
     You can now type `goG` to open `http://google.com/` in the current
    tab or `gnG` to open the quickmark in a new tab.  
     You can also mark groups of URLs with the following command:  
     `:qmark A http://forum1.com/, http://forum2.com/, imdb some person`  
     Typing `goA` will open `http://forum1.com/` in the current tab and
    the following two URLs in two new tabs, the `gnA` command will open
    all URLs in new tabs.

-   `:editqmark`, `:editqm`  
     Edit a specified quickmark.

-   `:delqmarks`, `:delqm`  
     Delete the specified quickmarks.  
     Examples:
    -   `:delqmarks A` will delete the `A` quickmark.
    -   `:delqmarks abcd` will delete the `a`, `b`, `c` & `d`
        quickmarks.
    -   `:delqmarks A-Z` will delete all quickmarks between the range
        from `A` to `Z`.

-   `:delmarks!`, `:delqm!`  
     Delete all quickmarks.

-   `:qmarks`  
     View all quickmarks in an interactive menu.

Managing quickmarks[¶](#Managing-quickmarks)
--------------------------------------------

You can change your quickmarks by editing
`$XDG_DATA_HOME/luakit/quickmarks` manually or by using the quickmarks
manager. To open the quickmarks manager type `:qmarks`. This should open
a menu widget in which you can select or change entries using:

-   `j`, `k` to move up/down
-   `e` to edit selected quickmark
-   `d` to delete selected quickmark
-   `q` or `Esc` to quit edition
