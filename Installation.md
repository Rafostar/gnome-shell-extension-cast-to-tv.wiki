## Install Extension

[<img src="https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/wiki/images/Gnome-Extensions.png" height="122">](https://extensions.gnome.org/extension/1544/cast-to-tv)

After installing from gnome extensions website remember to install required dependencies.
Requirements and information about how to install dependencies is in [readme](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv#installation).

**Or download latest stable release directly from GitHub [releases page](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/releases).<br>
Extract and install it by running `make install` in terminal.**

When installing with `make` you need have `gettext` package for compiling translations.

Installation from latest source code (unstable):
```
cd /tmp
git clone https://github.com/Rafostar/gnome-shell-extension-cast-to-tv.git
cd gnome-shell-extension-cast-to-tv
make install
cd ~/.local/share/gnome-shell/extensions/cast-to-tv@rafostar.github.com
npm install
```
---
On some linux distros `node` executable might end up installed as `nodejs` (we do not want that).<br>
You can verify it by running:
```
node --version
```
Node version 8+ is recommended. If you do not get the output but `nodejs --version` works, the easiest way to solve this is to create a symlink:
```
sudo ln -s `which nodejs` /usr/bin/node
```