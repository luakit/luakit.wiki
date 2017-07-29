***
# **_This wiki is currently out of date! (Issue #372)_**
***

[English version](Frequently Asked Questions)
## Загрузки

### Как изменить каталог загрузок по умолчанию?

В файле `rc.lua` ниже строки `require "downloads"` добавить/изменить следующее:

```lua
downloads.default_dir = os.getenv("HOME") .. "/downloads"
```

В данном примере переменной `downloads.default_dir`, хранящей путь для загрузок по умолчанию, присваивается значение `~/downloads`; Вы можете изменить его на то, что Вам больше подходит.

### Как сохранять всё в папку по умолчанию автоматически, без подтверждения?

В файле `rc.lua` ниже строки `require "downloads"` добавить/изменить следующее:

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

## Поведение

### Как избежать создания новых окон при переходе по некоторым ссылкам?

Создать новый обработчик для сигнала `"new-window-decision"` в модуле webview так, чтоб этот обработчик всегда вместо новых окон создавал новые вкладки.

In your `rc.lua` after `require "webview"` add (or modify) the following:

```lua
webview.init_funcs.window_decision = function (view, w)
    view:add_signal("new-window-decision", function (v, uri, reason)
        w:new_tab(uri)
        return true
    end)
end
```

## Стилизация

### Использую тёмную тему оформления; белый фон новой вкладки режет глаз, как этого избежать?

Это легко изменить, если установить свойство `webview.transparent`, чтобы сквозь фон вкладки был виден текущий фон темы GTK.

В файле `rc.lua` ниже строки `require "webview"` добавить/изменить следующее:

```lua
webview.init_funcs.set_win_trans = function (view, w)
    view.transparent = true
end
```

### А как настроить собственную `about:blank` (пустую) страницу?

Перехватив сигнал `"navigation-request"` в модуле webview при переходе по некоторым адресам (`"about:blank"` в нашем случае).

В файле `rc.lua` ниже строк `require "webview"` добавить/изменить следующее:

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