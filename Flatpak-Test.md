## Flatpak test

----

### [Ubuntu](https://jp.ubuntu.com/download)

* Install document : https://flatpak.org/setup/Ubuntu

version 24.10

Instruction 1 - Success

```
sudo apt install flatpak
sudo apt install gnome-software-plugin-flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```
Open target app and click install button, so click downloaded file.

e.g. [Pipeline](https://flathub.org/ja/apps/de.schmidhuberj.tubefeeder)

Retuned error when try run the app:

```
flatpak run de.schmidhuberj.tubefeeder

Note that the directories 

'/var/lib/flatpak/exports/share'
'/home/ubuntu/.local/share/flatpak/exports/share'

are not in the search path set by the XDG_DATA_DIRS environment variable, so
applications installed by Flatpak may not appear on your desktop until the
session is restarted.

bwrap: Creating new namespace failed: Permission denied
error: ldconfig failed, exit status 256
```

version [23.10 Japanese Remix](https://www.ubuntulinux.jp/News/ubuntu2310-ja-remix)

```
sudo apt install flatpak
```

Retuned error : ```Package flatpak is not available``` (Note: Not exact English error output, Japanese for such meaning.)

```
sudo add-apt-repository ppa:flatpak/stable
```

Retuned error : 404

### [Kubuntu](https://kubuntu.org/getkubuntu/)

* Install document : https://flatpak.org/setup/Kubuntu


version 24.10

```
sudo apt install kde-config-flatpak
```

Returned error:

```
Package kde-config-flatpak is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source
```

version 24.04

### Link
* [Flatpak issue](https://github.com/flatpak/flatpak/issues?q=is%3Aissue%20state%3Aopen%20ubuntu%20sudo%20apt%20install%20flatpak%20)(GitHub)
