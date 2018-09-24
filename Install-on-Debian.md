# Pre-requisites
You have to be `root` to execute these commands. Alternatively, you can change for a `sudoer` user and prepend `sudo` to the following commands.

# Preparing environment on Debian unstable
```
apt update && apt install debhelper libluajit-5.1-dev libsqlite3-dev libwebkit2gtk-4.0-dev lua-filesystem-dev luajit pkg-config git git-buildpackage
```

# Get `luakit` source code
```
cd ~
git clone -b debian/sid --single-branch https://github.com/luakit/luakit.git
```

# Create package
```
cd ~/luakit
gbp buildpackage -us -uc
```

# Install new package
```
cd ~/luakit
dpkg -i build/luakit_2:x.y_amd64.deb
apt install -f
```
where `x.y` is the version number.

# Launch `luakit`, with any user (not `root` please)
```
luakit
```