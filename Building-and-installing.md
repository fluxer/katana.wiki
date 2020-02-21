# Warning
Katana and KDE are not 100% compatible and installing Katana on system with KDE installed will most likely wreck havoc!

In case you face a build failure, please be patient. From time to time changes (not only to this project) introduce regressions which we may take care of in a few days as this is not a small project and it takes a good amount of time and effort to maintain it. Feel free to [open an issue](https://github.com/fluxer/katana/issues).

# Pre-build packages
Packages for Debian provided [here](https://github.com/fluxer/katana-debian), contributions welcome.

# Package files
In the main repo you can find [packaging](https://github.com/fluxer/katana/tree/master/packaging/) directory which holds files that can be used to create binary packages for some distributions. Feel free to make pull requests with packages files for your favourite distro.

# Requirements
This list is incomplete and contains mostly required and optional but highly recommended dependencies, CMake will let you know about found and otherwise dependencies so make sure to review the output when building. If desired install them and retry the build process.

CMake modules [shipped with kdelibs](https://github.com/fluxer/kdelibs/tree/master/cmake/modules) can give you a hint about what the project requires.

## Build-time
[CMake](http://www.cmake.org/) >= 3.0.2

[GNU Bison](https://www.gnu.org/software/bison/) >= ???

[Flex](https://www.gnu.org/software/flex/) >= ???

## Runtime
[Qt4](http://qt-project.org/) >= 4.8.2 or [Katie](https://github.com/fluxer/katie) >= 4.9.0

_If you are building with Katie you will need [QCA](https://github.com/fluxer/qca), [libdbusmenu-qt](https://github.com/fluxer/libdbusmenu-qt), [Poppler](https://github.com/fluxer/poppler) and [Attica](https://github.com/fluxer/attica) with support for it if you are building applications that require them (e.g. libktorrent and kget). If upstream agrees to accept the patches that may not be the case in the future._

_As of version 4.20.0 (to be released), Katie is required and Qt4 is no longer supported._

[X.Org](http://www.x.org/wiki/)
 - xmessage >= ???
 - xprop >= ???
 - xrandr >= ???
 - xrdb >= ???
 - xsetroot >= ???

[shared-mime-info](http://freedesktop.org/wiki/Software/shared-mime-info/) >= ???

[media-player-info](http://cgit.freedesktop.org/media-player-info/) >= ???

[tzdata](http://www.iana.org/time-zones) >= ???

[Lm_sensors](http://www.lm-sensors.org/) >= ???

[PCI Utilities](https://mj.ucw.cz/sw/pciutils/) >= ??? (alternatively Busybox build with CONFIG_LSPCI and CONFIG_LSUSB)

## Optional
[udisks](http://www.freedesktop.org/wiki/Software/udisks/) or udisks2 ([here](https://github.com/fluxer/udisks) is alternative of udisks2 without dependency on Polkit/PolicyKit)

[MPV](https://mpv.io/) >= ???

_For releases older than 4.19.0 [phonon](https://community.kde.org/Phonon) >= 4.7.0 is required instead of MPV_

_Building without MPV can significantly decrease the memory requirements but you will not get sound notifications, media files previous, etc._

[libdbusmenu-qt](https://launchpad.net/libdbusmenu-qt) >= ???

[strigi](https://projects.kde.org/projects/kdesupport/strigi) >= 0.6.3 ([here](https://github.com/fluxer/strigi) is alternative with some bugs fixed)

_Building without strigi can significantly boost file and directories access but you will not get extended metadata like images resolution in Dolphin tooltips for an example._

[upower](http://upower.freedesktop.org/) >= ??? ([here](https://github.com/fluxer/upower) is alternative of upower without dependency on Polkit/PolicyKit, also see [TODO](https://github.com/fluxer/katana/wiki/TODO))

[Poppler](http://poppler.freedesktop.org/) >= ???

# A word of advise
When building with non-standard prefix (e.g. /opt/kde4) you must have the following things in mind:

* Everything that will look for kdelibs (e.g. kde-baseapps, kde-workspace, etc.) must be aware of the prefix. The CMake bundled KDE4 module looks for /opt/kde4 and in addition what is set via `KDEDIRS` environmental variable. That means that if you do not build with prefix that is /opt/kde4 you will have to export `KDEDIRS` to the prefix you set during build configuration.

* Post installation you will have to ensure that the libraries installed can be found during runtime. This can be done via custom config in _/etc/ld.so.conf.d/_ or via `LD_LIBRARY_PATH` (if supported, musl and uClibc may not). If you do not ensure this `kde4-config` may be considered as not found and any software depending on kdelibs will fail to configure properly during build.

* Ensure that binaries can be found either via `PATH` override or symlinks (not recommended). This is again to ensure that `kde4-config` can be found during build configuration.

Some Operating Systems, such as the hardened Gentoo musl flavour, are a bit restrictive and all of the notes are very host dependent. You can read and get an idea how this can be achieved from [Beyond Linux From Scratch](http://www.linuxfromscratch.org/blfs/view/stable/kde/kf5-intro.html). While such installation is supported you really should consider normal installation when you know that it will not conflict with KDE4 or KDE5.

If you want to build things fast at the cost of slight runtime performance hit then you can set `CMAKE_BUILD_TYPE` to `MinSizeRel`. This will tell the compiler not to optimize for performance and reduce the build time a lot. Use of [Ninja](https://ninja-build.org/) is likely to help in this matter too.

# Building and installing components
```
git clone --depth=1 https://github.com/fluxer/katana
cd katana
./build.sh
```

If you decide to build from a stable release not via the script make sure you check (on regular basis, or just watch the repository) for patches being added to the release, they usually fix important issues. The patches may have offsets so make sure that your patch utility can handle such, Busybox's patch applet has bugs and we discourage its usage.