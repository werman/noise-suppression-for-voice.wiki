Since the plugin will be installed in the default LADSPA plugin location, you can also [go with the recommended way of loading the plugin by just using its name](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#module-ladspa-sink) `librnnoise_ladspa` instead of full path.

## Arch Linux

You can install [`noise-suppression-for-voice`](https://aur.archlinux.org/packages/noise-suppression-for-voice) from [AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository).


## Fedora

The package repository can be found on [Fedora Copr](https://copr.fedorainfracloud.org/coprs/lkiesow/noise-suppression-for-voice/).

```
sudo dnf copr enable -y lkiesow/noise-suppression-for-voice
sudo dnf install -y ladspa-realtime-noise-suppression-plugin
```