## Main Options
<p align="center">[[/images/Settings/Main.png|Cast to TV Config]]</p>

* **Receiver type** - select device type that will be receiving media you choose. Options are as follows:
  * **Chromecast** - selected file will be sent to your Chromecast or google cast enabled device. Extension will scan the network searching for Chromecast devices and send your media to the first Chromecast it finds.
  * **Web browser | Media player** - select this option if you are not using Chromecast, but other device (e.g. PC or smartphone). After file selection, the simple web server will be created, so you can access your content using [web player](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/wiki/Access-integrated-web-player) or other [media player](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/wiki/Playing-content-with-media-player).
* **FFmpeg path** - custom path to ffmpeg binary. Leaving this empty will use default system path. Usually there is no need to change this, unless you want to use custom ffmpeg build or it is installed in different location.
* **FFprobe path** - custom path to ffprobe binary. Usage is the same as in ffmpeg path above.
* **Listening port** - port that will be used for incoming connections and [web player](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/wiki/Access-integrated-web-player) access. Port 4000 is used by default. If something other is running on this port, change this field value.

## Remote Controller
<p align="center">[[/images/Settings/Remote.png|Cast to TV Config]]</p>

Settings related to the interactive remote. Chromecast remote only appears after connection with Chromecast has been established. Options in this section only apply when using Chromecast as your content receiver.
* **Remote position** - position of the show remote button on the Gnome top bar.
* **Seek backward/forward** - time to skip when clicking seek buttons on the remote. Value is in seconds.
* **Unify sliders** - show single slider. Toggle it between controlling playback and volume by clicking icon next to it. When disabled two separate sliders will be shown (only when media is seekable).
* **Show remote label** - display text next to remote icon on top bar. Disable to conserve space.

## Chromecast Options
<p align="center">[[/images/Settings/Chromecast.png|Cast to TV Config]]</p>

Chromecast related settings.
* **Chromecast selection** - Allows of selecting destination Chromecast device. Press refresh button to scan local network for all devices (this takes approximately 5 seconds). The results are saved and you do not need to run scan again unless you buy yourself another Chromecast device.
  * **Automatic** - Cast media to the first found Chromecast on your network. This option is useful if you have only one Chromecast plugged in at once. Then you do not have to manually choose device each time you cast.
* **Subtitles** - all settings related to displaying subtitles. You can choose one of the supported fonts, style, size multiplier (scale factor) and colors. Background color also allows adjusting the level of transparency.

When having problems with device detection check your [firewall settings](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/wiki/Firewall-rules) or set connection to use device IP instead with [cast-to-tv-config](https://github.com/Rafostar/cast-to-tv-config) tool.

Please note that when video is being transcoded ffmpeg handles subtitles rendering and above subtitles options are ignored.

## Other
<p align="center">[[/images/Settings/Other.png|Cast to TV Config]]</p>

### Media Encoding
Options in this section only apply when video is being transcoded. Otherwise files are send as they are.
* **Bitrate** - video max bitrate when converting formats. Value is in Mbps. Reduce it if you have slow WiFi connection. Change it to fix constant playback buffering at the cost of video quality drop.
* **Hardware acceleration** - set video transcoding type
  * **None** - software encoding will be used. Works on all devices, although needs much more CPU power.
  * **VAAPI** - hardware encoding using GPU. Works only on Intel and AMD graphics. Requires working vaapi drivers, and a GPU capable of **H.264 encoding**.

### Web Player
Options related to web player, when playing content through web browser.
* **Subtitles scale factor** - set subtitles size multiplier

### Miscallaneous
* **Music visualizer** - toggle visualizer on/off. This will create visualizations when playing music. Video is rendered using CPU software encoding, while audio is copied over (no audio quality loss). This option requires a lot of CPU power.

    This is how visualizations look like:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/Rafostar/gnome-shell-extension-cast-to-tv/images/Visualizer.gif" width="75%" height="75%">
</p>

* **Nautilus integration** - enable casting from file manager right click menu. Requires **nautilus-python** package to be installed. Installation for Ubuntu and Fedora is described in [readme](https://github.com/Rafostar/gnome-shell-extension-cast-to-tv/blob/master/README.md#installation).

## Modules
<p align="center">[[/images/Settings/Modules.png|Cast to TV Config]]</p>

This tab allows you to quickly **install/update** all required **npm modules**. After installation finishes the server app is automatically restarted. Before you run this both node and npm must be installed. All node modules are installed inside extension folder, so no root access is required and everything is removed when you uninstall extension.