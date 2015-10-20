**Unless otherwise stated some issues are not regressions in the fork and apply to the stock KDE too**

# General
 - get rid of KLimitedIODevice, patch: https://gist.github.com/fluxer/3b771b163a6f55b6dd7d (needs testing)
 - cleanup build system and move all CMake modules to kdelibs (WIP)
 - cleanup headers inclusions to speedup build times (WIP)
 - cleanup public interface link libraries declarations
 - get rid of custom const_iterator (WIP)
 - rework cookies server
 - use shared instead of static library for the solid tests in kdelibs
 - use sha-1 instead of md5 checksums in kate document handler?
 - use other means to hibernate/suspend as upower newer than v9.23 depends on systemd for that
 - remove Okular, KolourPaint and Plasma wallpaper addon (from kde-extraapps) dependency on QImageBlitz?
 - overhaul the system settings
 - make Lokalize open files in existing application instance
 - fix KGpg not respecting some first run assistant options
 - fix Plasma's independant widget option, regressions since the activities remove
 - fix Oxygen's pulsing progressbar, regression since the animations remove (used propery set by KWin)
 - fix Oxygen's toolbar not drawing expanded background on QToolBar, regression since the animations remove
 - fix 72 cursor size issue when OpenGL renderer is used, seems to be vsync issue
 - port [Kamera]() and [KFileReplace](https://www.kde.org/applications/utilities/kfilereplace/) which are using Qt3 code, they are bundled in kde-playground
 - document API that is not documented
 - introduce "Defaults" action in KCM dateandtimezone module (kde-workspace) to reset timezone to UTC
 - http://kde-apps.org/content/show.php/A+single+browser?content=137947
 - overall polishement and completeness
    - ensure all widgets have "what's this?" extended tooltip
    - complete translations
    - introduce icons in various actions and buttons where missing
    - make the UIs layout consistent, especially in the system settings
    - ...