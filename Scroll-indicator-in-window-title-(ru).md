***
# **_This wiki is currently out of date! (Issue #372)_**
***

[English version](Scroll indicator in window title)
# Индикатор прокрутки в заголовке окна

Для экономии места на экране строку состояния и адреса можно скрывать (см. [Скрыть строку состояния](Hiding the Statusbar)), но при этом не видно индикатора прокрутки страницы. В таком случае можно вынести его в заголовок окна.

Для этого в теле функции `update_scroll` в конфигурационном файле window.lua сразу после строки ```scroll:show()``` добавьте следующее:

```lua
    scroll:show()
    
    local title = w.view.title
    local uri = w.view.uri
    w.win.title = w.sbar.r.scroll.text .. " - " .. (title or "luakit") .. " - " .. (uri or "about:blank")
```