## Proxy manager
You can dynamically change and manage your proxy settings using build-in manager. To enter proxy settings mode, type `:proxy`. All settings are beings saved in `$HOME/.local/share/luakit/proxylist`.

## Adding new proxy setting

To add new proxy server, enter proxy mode and press `a`, then type `name{\w} address{.*}`. After that, new server configuration should appear on proxies list. This is equivalent to `:proxy` name address.

## Activating proxy setting

To activate already existing proxy configuration, enter proxy mode, select element and press `Return`. If you want to return to "no-proxy" mode, select None