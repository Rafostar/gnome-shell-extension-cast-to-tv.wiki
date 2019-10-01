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
```
After installing restart GNOME Shell and enable the extension using Gnome tweak tool.

Remember to install the required npm modules using the extension preferences (settings).

### NPM or NODE not installed message in extension prefs
The extension requires both `node` and `npm` to be installed in order to work. If you have them and still see this message when opening the extension preferences, then it is probably caused by a non-standard install path that makes them undetectable. This happens for example when node was installed with `nvm`. It can be solved by creating symbolic links to these apps.
```
sudo ln -s /custom/path/to/npm /usr/bin/npm
```