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
dpkg -i build/luakit2_x.y_amd64.deb
```
where `x.y` is the version number.

# Launch `luakit`
```
luakit
```