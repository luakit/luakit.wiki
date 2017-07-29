***
# **_This wiki is currently out of date! (Issue #372)_**
***

Handy for i.e. dogfooding. This page is possibly superfluous for those to whom this is obvious.

First go to where you downloaded luakit too, there, `make`.

`mkdir ~/.bin`, and in `~/.bashrc` add `export PATH=/home/$USER/.bin:$PATH` then `ln -s <luakit directory>/luakit` in `~/.bin`, now it should see that directory.

I found that the directory is run from matters.. Which can be annoying, `package.path` and `capi.luakit.install_path` seem to fix it. In `config/rc.lua`:

    capi = { luakit=luakit }
    
    local ipath = "/home/jasper/oproj/browsing/luakit-used/"
    capi.luakit.install_path = ipath
    
    local list = { --Otherwise pita to read.
    --   "./?.lua",
       "./usr/share/luajit-2.0.3/?.lua",
       "/usr/local/share/lua/5.1/?.lua",
       "/usr/local/share/lua/5.1/?/init.lua",
       "/usr/share/lua/5.1/?.lua",
       "/usr/share/lua/5.1/?/init.lua",
    --   "./lib/?.lua", -- Don't want the current directory to matter.
    --   "./lib/?/init.lua",
    --   "./config/?.lua",
    --   "./config/?/init.lua",   
       -- Our stuff
       ipath .. "config/?.lua",
       ipath .. "config/?/init.lua",   
       ipath .. "config/?.so",
       ipath .. "lib/?.lua",
       ipath .. "lib/?/init.lua",   
       ipath .. "config/?.so",   
       "/etc/xdg/luakit/?.lua",
       "/etc/xdg/luakit/?/init.lua",
       "/usr/local/share/luakit/lib/?.lua",
       "/usr/local/share/luakit/lib/?/init.lua"
    }
    package.path = table.concat(list, ";")
