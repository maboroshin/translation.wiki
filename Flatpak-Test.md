## Flatpak test on Linux USB live boot

----

### [Ubuntu](https://jp.ubuntu.com/download)

* Install document : https://flatpak.org/setup/Ubuntu

version 24.10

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
```

```
Note that the directories 

'/var/lib/flatpak/exports/share'
'/home/ubuntu/.local/share/flatpak/exports/share'

are not in the search path set by the XDG_DATA_DIRS environment variable, so
applications installed by Flatpak may not appear on your desktop until the
session is restarted.

bwrap: Creating new namespace failed: Permission denied
error: ldconfig failed, exit status 256
```

----

version [23.10 Japanese Remix](https://www.ubuntulinux.jp/News/ubuntu2310-ja-remix)

```
sudo apt install flatpak
```

Retuned error : ```Package flatpak is not available``` (Note: Not exact English error output, Japanese for such meaning)

So, try old method

```
sudo add-apt-repository ppa:flatpak/stable
```

Retuned error : 404

----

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

Error: Package 'kde-config-flatpak' has no installation candidate
```

So, try old method
```
sudo add-apt-repository ppa:alexlarsson/flatpak
```

Returned:
```
PPA publishes dbgsym, you may need to include 'main/debug' component
Repository: 'Types: deb
URIs: https://ppa.launchpadcontent.net/alexlarsson/flatpak/ubuntu/
Suites: oracular
Components: main
'
Description:
 Linux application sandboxing and distribution framework
More info: https://launchpad.net/~alexlarsson/+archive/ubuntu/flatpak
Adding repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Ign:1 cdrom://Kubuntu 24.10 _Oracular Oriole_ - Release amd64 (20241007.6) oracular InRelease
Hit:2 cdrom://Kubuntu 24.10 _Oracular Oriole_ - Release amd64 (20241007.6) oracular Release
Hit:4 http://archive.ubuntu.com/ubuntu oracular InRelease                                                    
Hit:5 http://archive.ubuntu.com/ubuntu oracular-updates InRelease                                            
Hit:6 http://security.ubuntu.com/ubuntu oracular-security InRelease                                     
Ign:7 https://ppa.launchpadcontent.net/alexlarsson/flatpak/ubuntu oracular InRelease                    
Err:8 https://ppa.launchpadcontent.net/alexlarsson/flatpak/ubuntu oracular Release
  404  Not Found [IP: 185.125.190.80 443]
Reading package lists... Done
E: The repository 'https://ppa.launchpadcontent.net/alexlarsson/flatpak/ubuntu oracular Release' does not have a Release file.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```

```
sudo apt update
sudo apt install flatpak
sudo apt install plasma-discover-backend-flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

```
Note that the directories 

'/var/lib/flatpak/exports/share'
'/home/kubuntu/.local/share/flatpak/exports/share'

are not in the search path set by the XDG_DATA_DIRS environment variable, so
applications installed by Flatpak may not appear on your desktop until the
session is restarted.
```

Retuned error when try run the app:

```
flatpak run de.schmidhuberj.tubefeeder
```

```
Note that the directories 

'/var/lib/flatpak/exports/share'
'/home/kubuntu/.local/share/flatpak/exports/share'

are not in the search path set by the XDG_DATA_DIRS environment variable, so
applications installed by Flatpak may not appear on your desktop until the
session is restarted.

bwrap: Creating new namespace failed: Permission denied
error: ldconfig failed, exit status 256
```

----

version 24.04

Underconstruction

### Misc

Command for terminal messages in English

```
export LANG=en_US.UTF-8
```

### Link
* [Flatpak issue](https://github.com/flatpak/flatpak/issues?q=is%3Aissue%20state%3Aopen%20ubuntu%20sudo%20apt%20install%20flatpak%20)(GitHub)
