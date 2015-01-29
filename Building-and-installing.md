# Warning
Katana and KDE are not 100% compatible and installing Katana on top of system with KDE installed will most likely wreck havoc!

# Requirements
**WARNING: this list is incomplete, cmake will let you know about found and otherwise dependencies so make sure to review the output and if desired satisfy them**

## Build-time
[CMake](http://www.cmake.org/) >= ???

bison

flex

## Runtime
[Qt4](http://qt-project.org/) >= 4.8.2

[QtWebkit](https://gitorious.org/webkit/qtwebkit-23/source/HEAD) >= ??? (you can use Webkit bundled with Qt4 too)

[OpenSSL](https://www.openssl.org/) >= ??? or [libressl](http://www.libressl.org/) >= ???

[bzip2](http://www.bzip.org/) >= ???

[libarchive](http://www.libarchive.org/) >= 3.0.3

[Libgcrypt](http://www.gnu.org/software/libgcrypt/) >= ???

[libxml2](http://xmlsoft.org/) >= ???

[Enchant](http://www.abisource.com/projects/enchant/) >= ???

[Hunspell](http://hunspell.sourceforge.net/) >= ???

X.Org
 - X11 >= ???
 - Xcomposite >= ???
 - Xdamage >= ???
 - Xext >= ???
 - Xinerama >= ???
 - XRes >= ???
 - Xrender >= ???
 - xcb-util-image >= ???
 - xcb-util-keysyms >= ???
 - xcb-util-renderutil >= ???
 - xcb-util-wm >= ???
 - xmessage >= ???
 - xprop >= ???
 - xrandr >= ???
 - xrdb >= ???
 - xsetroot >= ???

[Mesa 3D](http://mesa3d.sourceforge.net/) >= ???

[udisks](http://www.freedesktop.org/wiki/Software/udisks/) or udisks2 ([here](https://github.com/fluxer/udisks) is alternative of udisks2 without dependency on Polkit/PolicyKit)

[phonon](https://community.kde.org/Phonon) >= 4.7.0

[tzdata](http://www.iana.org/time-zones) >= ???

## Optional
[zlib](http://www.zlib.net/) >= ???

[BlueZ](http://www.bluez.org/) >= 5.x

[QJSON](http://qjson.sourceforge.net/) >= ???

[ACL](https://savannah.nongnu.org/projects/acl) >= ???

[Hspell](http://hspell.ivrix.org.il/) >= ???

[media-player-info](http://cgit.freedesktop.org/media-player-info/) >= ???

[libdbusmenu-qt](https://launchpad.net/libdbusmenu-qt) >= ???

[shared-mime-info](http://freedesktop.org/wiki/Software/shared-mime-info/) >= ???

[Avahi](http://www.avahi.org/) >= ???

[grantlee](https://www.gitorious.org/grantlee/pages/Home) >= ???

[strigi](https://projects.kde.org/projects/kdesupport/strigi) >= 0.6.3

udev (systemd, eudev, etc.) >= ???

[upower](http://upower.freedesktop.org/) >= ??? ([here](https://github.com/fluxer/upower) is alternative of upower without dependency on Polkit/PolicyKit)

[HTML Tidy](http://tidy.sourceforge.net/) >= ???

[Qalculate](http://qalculate.sourceforge.net/) >= ???

[libraw1394](https://ieee1394.wiki.kernel.org/index.php/Main_Page) >= ???

[libusb-compat](http://libusb.info/) >= ???

[libxklavier](http://www.freedesktop.org/wiki/Software/LibXklavier/) >= ???

[Lm_sensors](http://www.lm-sensors.org/) >= ???

[PCI Utilities](http://www.lm-sensors.org/) >= ??? (alternatively Busybox build with CONFIG_LSPCI and CONFIG_LSUSB)

[qimageblitz](http://download.kde.org/stable/qimageblitz/)  >= ???

[NetworkManager](https://wiki.gnome.org/Projects/NetworkManager) >= ???

[jasper](http://www.ece.uvic.ca/~frodo/jasper/) >= ???

[libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/) >= ???

[Kerberos](http://web.mit.edu/kerberos/) >= ???

[Alsa](http://www.alsa-project.org/) >= ???

[PulseAudio](http://www.freedesktop.org/wiki/Software/PulseAudio/) >= ???

[LibSSH](http://www.libssh.org/) >= ???

[libmtp](http://libmtp.sourceforge.net/) >= ???

[Exiv2](http://www.exiv2.org/) >= ???

[Gpgme](https://www.gnupg.org/related_software/gpgme/) >= ???

[gpsd](http://catb.org/gpsd/) >= ???

[prison](https://projects.kde.org/projects/kdesupport/prison) >= ???

[PAM](http://www.linux-pam.org/) >= ???

[ebook-tools](http://sourceforge.net/projects/ebook-tools/) >= ???

[FFmpeg](https://www.ffmpeg.org/) >= ???

[Poppler](http://poppler.freedesktop.org/) >= ???

[parted](https://www.gnu.org/software/parted/) >= ???

[libatasmart](https://launchpad.net/libatasmart) >= ???

[SQLite](https://sqlite.org/) >= ???

[CUPS](http://www.cups.org/) >= ???

[Little CMS](http://www.littlecms.com/) >= ???

[LibTIFF](http://www.remotesensing.org/libtiff/) >= ???

[DjVulibre](http://djvu.sourceforge.net/) >= ???

[libcanberra](https://launchpad.net/libcanberra) >= ???

[libmms](http://sourceforge.net/projects/libmms/) >= ???

[TagLib](http://taglib.github.io/) >= ???

[libkdcraw](https://projects.kde.org/projects/kde/kdegraphics/libs/libkdcraw) >= ???

[libkexiv2](https://projects.kde.org/projects/kde/kdegraphics/libs/libkexiv2) >= ???

[XZ Utils](http://tukaani.org/xz/) >= ???

# Building components
```
git clone --depth=1 https://github.com/fluxer/ariya-icons
mkdir icons-build && cd icons-build
cmake ../ariya-icons \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr
make
make install
cd ..
```

***
```
git clone --depth=1 https://github.com/fluxer/kdelibs
mkdir kdelibs-build && cd kdelibs-build
cmake ../kdelibs \
        -DCMAKE_BUILD_TYPE=Release \
        -DKDE4_BUILD_TESTS=OFF \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DSYSCONF_INSTALL_DIR=/etc \
        -DWITH_FAM=OFF
make
cd ..
```

**Notes**
- WITH_SOLID_UDISKS2 is no longer supported, udisks2 is prefered over udisks if found
- Use -KDE_DEFAULT_HOME="\<dir\>" to specify used to store configs in, e.g. ".blah" (default is ".katana") but beware that migration from KDE releases prior to 4.14 is not supported

***
```
git clone --depth=1 https://github.com/fluxer/kde-baseapps
mkdir baseapps-build && cd baseapps-build
cmake ../kde-baseapps \
        -DCMAKE_BUILD_TYPE=Release \
        -DKDE4_BUILD_TESTS=OFF \
        -DCMAKE_INSTALL_PREFIX=/usr
make
cd ..
```

***
```
git clone --depth=1 https://github.com/fluxer/kde-workspace
mkdir workspace-build && cd workspace-build
cmake ../kde-workspace \
        -DCMAKE_BUILD_TYPE=Release \
        -DKDE4_BUILD_TESTS=OFF \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DSYSCONF_INSTALL_DIR=/etc \
        -DWITH_Xmms=OFF
make
cd ..
```


***
```
git clone --depth=1 https://github.com/fluxer/kde-extraapps
mkdir extraapps-build && cd extraapps-build
cmake ../kde-extraapps \
        -DCMAKE_BUILD_TYPE=Release \
        -DKDE4_BUILD_TESTS=OFF \
        -DCMAKE_INSTALL_PREFIX=/usr
make
cd ..
```

***
```
git clone --depth=1 https://github.com/fluxer/kde-l10n
mkdir l10n-build && cd l10n-build
cmake ../kde-extraapps \
        -DCMAKE_BUILD_TYPE=Release \
        -DKDE4_BUILD_TESTS=OFF \
        -DCMAKE_INSTALL_PREFIX=/usr
make
cd ..
```

# Installing

```
sudo make -C icons-build install
sudo make -C kdelibs-build install
sudo make -C baseapps-build install
sudo make -C workspace-build install
sudo make -C extraapps-build install
sudo make -C l10n-build install
```