## Synopsis

NOTE: The following is obsolete, following the API change described [here](http://mason-larobina.github.com/luakit/news/luakit-2012.03.25.html): "Replaced luakit.{set,get}_selection functions with .selection table with settable/gettable .primary .secondary .selection properties. Clearing selections is simple with luakit.selection.primary = nil."

```lua
text = luakit.get_selection()
text = luakit.get_selection(atom)
luakit.set_selection(text)
luakit.set_selection(atom, text)
```

## Description

Functions that copies data to and from X window clipboards.

## Arguments

atom is the name of X window atom. In other words it specifies which clipboard should be used. Only three atoms are supported:
- "primary" - it is what most traditional X window programs use
- "secondary" - secondary selection
- "clipboard" - the clipboard (it is what most program use for Ctrl+C/Ctrl+X/Ctrl+V operations)

In fact luakit checks only the first character of atom string, so luakit.get_selection("clipboard") can be abbreviated to luakit.get_selection("c"). If no atom specified, "primary" is used.

text is a string to be coipied to clipboard.

## Return value
`luakit.get_selection()` returns a string - a content of the given clipboard.

`luakit.set_selection()` does not return anything.