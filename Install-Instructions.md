## Dependencies

 * [GTK2+](http://gtk.org)
 * [Lua](http://lua.org) (5.1)
 * lfs (lua file system)
 * [libwebkit](http://webkit.org) (webkit-gtk)
 * [libunique](http://live.gnome.org/LibUnique)
 * [sqlite3](http://sqlite.org)
 * help2man

## Compiling

To compile the stock luakit run:

    make

To link against [LuaJIT](http://luajit.org) run:

    make USE_LUAJIT=1

To build without [libunique] (which uses dbus) run:

    make USE_UNIQUE=0

To build with a custom compiler run:

    make CC=clang

Note to packagers: you may wish to build luakit with:

    make DEVELOPMENT_PATHS=0

To prevent luakit searching in relative paths (`./config` & `./lib`) for
user configs.

The `USE_LUAJIT=1`, `USE_UNIQUE=0`, `PREFIX=/path`, `DEVELOPMENT_PATHS=0`,
`CC=clang` build options do not conflict. You can use whichever you desire.

## Installing

To install luakit run:

    sudo make install

The luakit binary will be installed at:

    /usr/local/bin/luakit

And configuration files to:

    /etc/xdg/luakit/

And the luakit libraries to:

    /usr/local/share/luakit/lib/

To change the install prefix you will need to re-compile luakit with the
following commands:

    make clean
    make PREFIX=/usr
    sudo make PREFIX=/usr install

<!--
vim: et:sw=4:ts=8:sts=4:tw=79
-->
