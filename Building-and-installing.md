# Warning
Katana and KDE are not 100% compatible and installing Katana on system with KDE installed will most likely wreck havoc!

In case you face a build failure, please be patient. From time to time changes (not only to this project) introduce regressions which we may take care of in a few days as this is not a small project and it takes a good amount of time and effort to maintain it. Feel free to [open an issue](https://github.com/fluxer/katana/issues).

## Status
[![Build status](https://ci.appveyor.com/api/projects/status/lx1y5xk7npfq2e4h?svg=true)](https://ci.appveyor.com/project/fluxer/kdelibs)
[![Build status](https://ci.appveyor.com/api/projects/status/swyonr64riia6wr9?svg=true)](https://ci.appveyor.com/project/fluxer/kde-baseapps)
[![Build status](https://ci.appveyor.com/api/projects/status/wtmfmrecrntqgw9b?svg=true)](https://ci.appveyor.com/project/fluxer/kde-workspace)
[![Build status](https://ci.appveyor.com/api/projects/status/dkmq0pb9cgaq2uci?svg=true)](https://ci.appveyor.com/project/fluxer/kde-extraapps)

# Pre-build packages
Packages for Debian 11 provided [here](https://github.com/fluxer/katana-debian), packages for Ubuntu 20.04 provided [here](https://github.com/fluxer/katana-ubuntu), packages for FreeBSD 13.0 provided [here](https://github.com/fluxer/katana-freebsd). Contributions welcome.

# Package files
In the main repo you can find [packaging](https://github.com/fluxer/katana/tree/master/packaging/) directory which holds files that can be used to create binary packages for some distributions. Feel free to make pull requests with packages files for your favourite distro.

Note that Katana is packaged in such a way that all optional and recommended dependencies will be installed, if possible. The screen saver for example optionally depends on [XScreenSaver](https://www.jwz.org/xscreensaver/) but will function without it, the [spec](https://people.freedesktop.org/~hadess/idle-inhibition-spec/re01.html) does not mention any functionality other than inhibition which is done via the power manager. Ofcourse deviations from the spec have been made but for compatibility the screen saver implements the locker interface too.

# Requirements
This list is incomplete and contains mostly runtime dependencies which may not be obvious, CMake will let you know about found and otherwise dependencies so make sure to review the output when building. If desired install them and retry the build process.

CMake modules [shipped with kdelibs](https://github.com/fluxer/kdelibs/tree/master/cmake/modules) can give you a hint about what the project requires.

## Build-time
[CMake](https://cmake.org/) >= 3.0.2

[Katie](https://github.com/fluxer/katie) >= 4.11.0

## Runtime
[X.Org](https://www.x.org/wiki/)
 - xmessage >= ???
 - xprop >= ???
 - xrandr >= ???
 - xrdb >= ???
 - xsetroot >= ???
 - xauth >= ???
 - setxkbmap >= ???
 - xmodmap >= ???
 - iceauth >= ???

[shared-mime-info](https://freedesktop.org/wiki/Software/shared-mime-info/) >= 0.70

[media-player-info](https://cgit.freedesktop.org/media-player-info/) >= ???

[tzdata](https://www.iana.org/time-zones) >= ???

[Lm_sensors](https://hwmon.wiki.kernel.org/lm_sensors) >= ???

[PCI Utilities](https://mj.ucw.cz/sw/pciutils/) >= ??? (alternatively [Busybox](https://busybox.net/) build with `CONFIG_LSPCI` and `CONFIG_LSUSB`)

[icoutils](https://www.nongnu.org/icoutils/) >= ???

[ctags](https://ctags.io/) >= ???

[cppcheck](http://cppcheck.sourceforge.net/) >= ???

[xdg-utils](https://freedesktop.org/wiki/Software/xdg-utils/) >= ???

[Libxml2](http://xmlsoft.org/) >= ???

[xsltproc](http://xmlsoft.org/xslt/) >= ???

[Mtools](https://www.gnu.org/software/mtools/) >= ???

[GDB](https://www.gnu.org/software/gdb/) >= ??? (alternatively [LLDB](https://lldb.llvm.org/))

[DejaVu Fonts](https://dejavu-fonts.github.io/) >= ???

[DjVuLibre](http://djvu.sourceforge.net/) >= ???

[iso-codes](https://salsa.debian.org/iso-codes-team/iso-codes) >= ???

[FreeRDP](https://www.freerdp.com/) >= ???

[rar](https://www.rarlab.com/) >= ???

[unrar](https://www.rarlab.com/rar_add.htm) >= ???

[lrzsz](https://ohse.de/uwe/software/lrzsz.html) >= ???

[findutils](https://www.gnu.org/software/findutils/) >= ???

[ghostscript](https://www.ghostscript.com/) >= ???

[cryptsetup](https://gitlab.com/cryptsetup/cryptsetup) >= ???

[QEMU](https://www.qemu.org/) >= ???

[XScreenSaver](https://www.jwz.org/xscreensaver/) >= ???

[TeX Live](https://www.tug.org/texlive/) >= ???

[USB Vendor/Device IDs Database](http://www.linux-usb.org/) >= ???

[libqrencode](https://fukuchi.org/works/qrencode/index.html.en) >= ???

## Optional
[MPV](https://mpv.io/) >= 0.23.0

_Building without MPV can significantly decrease the memory requirements but you will not get sound notifications, media files previous, etc._

[upower](https://upower.freedesktop.org/) >= ??? ([here](https://github.com/fluxer/upower) is alternative of upower without dependency on Polkit/PolicyKit)

[libdbusmenu-qt](https://github.com/fluxer/libdbusmenu-qt) >= 0.6.0

versions prior to 4.21.0 (to be released) require [strigi](https://github.com/fluxer/strigi) >= 0.9

versions prior to 4.21.0 (to be released) require [Poppler](https://github.com/fluxer/poppler) >= 0.28.0

_Building without strigi can significantly reduce file and directories access time but metadata, such as images resolution, will not be available in Dolphin tooltips for example._

# A word of advise
When building with non-standard prefix (e.g. /opt/kde4) you must have the following things in mind:

* Everything that will look for kdelibs (e.g. kde-baseapps, kde-workspace, etc.) must be aware of the prefix. The CMake bundled KDE4 module looks for /opt/kde4 and in addition what is set via `KDEDIRS` environmental variable. That means that if you do not build with prefix that is /opt/kde4 you will have to export `KDEDIRS` to the prefix you set during build configuration.

* Post installation you will have to ensure that the libraries installed can be found during runtime. This can be done via custom config in _/etc/ld.so.conf.d/_ or via `LD_LIBRARY_PATH` (if supported, musl and uClibc may not). If you do not ensure this `kde4-config` may be considered as not found and any software depending on kdelibs will fail to configure properly during build.

* Ensure that binaries can be found either via `PATH` override or symlinks (not recommended). This is again to ensure that `kde4-config` can be found during build configuration.

Some Operating Systems, such as the hardened Gentoo musl flavour, are a bit restrictive and all of the notes are very host dependent. You can read and get an idea how this can be achieved from [Beyond Linux From Scratch](http://www.linuxfromscratch.org/blfs/view/stable/kde/kf5-intro.html). While such installation is supported you really should consider normal installation when you know that it will not conflict with KDE4 or KDE5.

If you want to build things fast at the cost of slight runtime performance hit then you can set `CMAKE_BUILD_TYPE` to `MinSizeRel`. This will tell the compiler not to optimize for performance and reduce the build time a lot. Use of [Ninja](https://ninja-build.org/) is likely to help in this matter too.

# Building and installing sub-projects
```
git clone --depth=1 https://github.com/fluxer/katana
cd katana
./build.sh
```

If you decide to build from a stable release not via the script make sure you check (on regular basis, or just watch the repository) for patches being added to the release, they usually fix important issues. The patches may have offsets so make sure that your patch utility can handle such, Busybox's patch applet has bugs and its usage is discouraged.

# Host setup
The authentication for various actions such as date, time, etc. settings administration required by D-Bus helpers requires a `wheel` group. Refer to your distribution documentation, e.g. [https://wiki.debian.org/WHEEL/PAM](https://wiki.debian.org/WHEEL/PAM) for Debian. Alternatively you can change the appropriate files post installation, that includes `dbus_policy.stub` and `dbus_service.stub` usually installed in `/usr/share/apps/kauth`. System D-Bus daemon is also required, usually started by init system service.

The open files limit on FreeBSD, NetBSD, OpenBSD and DragonFly BSD is known to be low thus you may have to increase it to a more reasonable value such as 4096. To increase  it temporary use the following command:
```
ulimit -n 4096
```
Note that you have to do that prior to starting Katana Desktop Environment, i.e. in the parent Shell process. To increase it permanently or for specific applications look into the documentation of the platform you are using it on.

Some services, such as [UPower](https://upower.freedesktop.org/) and [ConsoleKit2](https://github.com/ConsoleKit2/ConsoleKit2) which are used for power management, require the system [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) daemon to be running. Again, refer to your platform documentation for that.

# Other things to note
On [OpenIndiana](https://www.openindiana.org/) the `LD_BIND_NOW` override in [startkde](https://github.com/fluxer/kde-workspace/blob/master/startkde.cmake) script may cause `kdeinit4` to core dump, removing it should solve the problem.
