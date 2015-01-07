**This list contains mostly highlights and is incomplete. As of 09.12.2014 changes are listed on the [releases](https://github.com/fluxer/katana/releases) page on per release base**

* changed default wallpaper for air theme to Ariya
* changed bash scripts shebangs to #!/bin/bash to avoid requirement for /usr/bin/env
* changed default theme for KDM to ariya
* changed fallback cursor theme from Oxygen_Black to Oxygen_White
* changed default home directory to .katana
* changed default home page of Konqueror to blank, used to be introduction
* changed default settings for Konqueror to make use of tabs
    - removed tabbedbrowsing profile
* changed minimum KDE/Katana versions requirements to 4.14.3
* updated dbus interfaces (requires Qt 4.8.2 or newer)
* updated Ark to use new Libarchive API making it ready for 4.0
    - 7z CLI plugin dropped in favour of Libarchive
    - Zip CLI plugin dropped in favour of Libarchive
    - required Libarchive version is 3.0.3 or newer as a result of the changes mentioned above
* updated Solid UPower backend for versions >= 0.99.0 (backport)
* updated sources to not use deprecated APIs where possible (incomplete)
    - KNewMenu -> KNewFileMenu in Konqueror popup menu
    - Phonon::MediaSource::MediaSource	(	const QString & 	fileName	)	-> Phonon::MediaSource::MediaSource	(	const QUrl & 	url	)	in knotify, kaccess, KCM devices preferences ...
    - ...
* replaced about logo in help dialog with custom one to avoid copyright issues and make the project destinguishable
* renamed default ksplash theme to Elarun and replaced the default one with Ariya
* find smbd via KStandardDirs::findExe() instead of hardcoding check for /usr/sbin/smbd in KIO and Dolphin share plugin (kdenetwork-shareplugin)
* use more common 'xhtml+xml' in quicklaunch applet to find browser upon initial configuration
* moved 'text/html' lookup after 'application/xhtml+xml' to avoid detecting text-editor before actual web-browser
* increased system load graph interval to 1sec (was 0.5sec) as it causes ~10% workload per CPU core reducing it to ~5%
* notify with popup when KGet downloads finish
* converted kdebugdialog as KCM module
* KGet starts downloading immidiatly after adding new transfer
* all Doplhin sort roles move to single sub-menu
* Dolphin menu bar shown by default now, being an exception causes only confusion
* on linux use poweroff and reboot from KDM to halt/reboot respectively which are compliant with Busybox too
* KGpg uses gzip compression by default for encyrpted folders
+ forked Quassel as Kuassel with improved KDE integration (incomplete)
+ run all system xinitrc shell scripts from KDM, most distribution are carrying patch for this
+ implemented context menu for Ark (backport)
+ added Oxygen Konsole color scheme and set as default
+ fixed the problem that filelight always scan across filesystem boundary (patch from https://git.reviewboard.kde.org/r/120707/)
+ made the udisks2 detection automatic
    - udisks2 prefered over udisks(1) for Solid backend
    - udisks2 prefered over udisks(1) for Partition Manager backend
+ reviewed timezone daemon and helper
    - make the helper create a symlink instead of copy and separated logic for /etc/localtime removal
    - extend support beyond /usr/share/zoneinfo
    - Solaris/BSD rc.conf support dropped
+ removed/fixed unused variables and definitions (incomplete)
    - removed unused variable(s) in kcodecs
    - removed unused variable(s) in libktorrent
    - removed unused variable(s) in kinfocenter
    - removed unused definition of clearPassword() in kinfocenter's linux base
    - fixed unused variable(s) warning(s) in kdeui proxy model test
    - fixed unused variable(s) warning(s) in kitemset test
    - fixed unused variable(s) warning(s) in kwalletd auto-close test
    - removed unused definition of setCheckState in konqueror session manager
    - removed unused argc and argv from opengltest
+ fixed struct <-> class warnings (incomplete)
    - KWindowInfo
    - ...
+ fixed a few UI warnings
    - KWin glide effect config UI
    - KGet metalink creator  UI
    - ...
+ Dolphin Samba share plugin now reports errors (incomplete)
+ attempt to port away kfloppy from K3Process to KProcess (builds but not tested)
+ making use of xkb and avoid use of deprecated API for keysyms when possible
+ fixed QString and char* concentration in partitionmanager
+ extend KDM old directories support in genkdmconf
+ DBus backend for KAuth removing Polkit/PolicyKit requirement
+ merged kwebkitpart into kdelibs
+ merged kde-base-artowork, kde-runtime, kio-mtp and kwalletmanager into kde-workspace
+ merged konsole, kate and dolphin-plugins into kde-baseapps
+ merged ... into one kde-extraapps bundle
+ merged translations into one kde-l10n bundle, still they can be build separately
+ updated/introduced Bulgarian transations here and there
    - about-distro service (.desktop) file
+ reworked babelfish plugin for Konqueror
    - uses Google translate only
    - can be invoked on https protocol web pages as well now
    - automatic translation (auto->auto), most likely depends on GEO location
    - simplified language selection menus by adding choices to top-level action menu
    - improved text-selection detection
- removed fake MIME types that cause warnings, some distributions carry a patch for this and it is also done in KDE5
- removed remote widgets and access support of Plasma, there is no reason to reinvert remote desktop application and have it into libplasma
    - QCA2 is no longer necessary for kdelibs, was optional dependency
- dropped XScreenSaver support
- replaced bugs.kde.org and submit@bugs.kde.org with custom ones
    - bug report dialog with direct URL opening defined in kglobalsettings as BUG_REPORT_URL
    - default email for bug submits changed (the address is temporary) and  defined in kglobalsettings as BUG_REPORT_EMAIL
- removed KWin scripting support
- removed KActivities support
    - Plasma
    - Dolphin
    - Kate
    - Konqueror
    - Gwenview
    - Okular
    - taskmanager library
- removed mostly useless configure script in kdelibs
- removed Konqueror introduction and about pages support
- removed Konqueror dev profile (KDE specifiec)
- removed handbook entry from help menu UI widget (handbook removed)
- removed deprecated animator driver for Plasma
- removed HAL backends for Solid and Powerdevil
- removed Plasma notebook shell
- removed Plasma support for components installation via PacakgeGit
- removed all configuration update tools and configs, migration from KDE releases prior to 4.14.3 is not supported
- removed aspell support (old and mostly not maintained)
- removed old API usage in Dolphin (kdelibs 4.6.0 specifiec)
- removed Baloo support of Dolphin
- removed Nepomuk/Soprano support
    - undeprecated KFileMetadataInfo as it is alternative to Nepomuk2::FileMetadata
    - undeprecated KFileMetaDataWidget as it is alternative to Nepomuk2::FileMetaDataWidget
    - undeprecated KFileMetaDataConfigurationWidget as it is an alternative to Nepomuk2::FileMetaDataConfigurationWidget
    - undeprecated PredicateProperties::PredicateProperties as it is an alternative to Nepomuk::Types::Property
    - KActivities does not support it too
    - gwenview does not support it too
    - KGet does not support it too
    - ...
- removed Qt3/KDE3 support
    - removed Konsole's KDE3 color schemes support
    - removed KDE3 related cruft in CMake modules
    - ...
- removed KdepimLibs and Boost requirements
    - events are not longer displayed in Plasma calendar applet
    - drkonqi no longer sends bugs reports (was KDE specifiec) but opens BUG_REPORT_URL and fills in some data (works with Github only for now). Backtrace can still be saved to file
    - KUser support for Samba/LDAP has been dropped
    - Akregator does not support PIM progress integration
- removed support for Akonadi
- dropped static build support (used on Windows)
- removed KHTML, KJS and KJSEmbed
    - khelpcenter, man kioslave and classic Systemsettings view are gone
    - handbook entry from help menu UI widget is gone
    - documentation/handbook is gone
    - removed Okular CHM generator
    - removed Okular JS scriptor
    - removed JS support for kross
    - moved html defaults defines to global settings header (kglobalsettings.h) for some sort of compatibility
    - removed KHTML requirement of Ark
    - removed article viewer support of Akregator
    - replaced KHTMLPart with KWebKitPart
    - replaced KHTMLView with KWebView
- removed Windows and Mac (Apple) family platforms support
    - incomplete Q_OS_DARWIN/Q_OS_MAC/Q_WS_MACX
    - incomplete _win.*/_mac.*
    - incomplete _WIN32 || defined _WIN64)
- removed old KWin client decorators (kwin3)
- removed simple ksplash theme