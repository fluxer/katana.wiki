**Unless otherwise stated some issues are not regressions in the fork and apply to the stock KDE too**

**The list is going to be superseeded by [issues](https://github.com/fluxer/katana/issues) assigned to milestones so make sure you check those out**

# General
 - the screen locker should allow (optionally) to shutdown/reboot the system but only by the user who locked the session and if he is the only one logged in, maybe user switching too
 - use KIO generated thumbnails in gwenview
 - replace KJS with QtScript/QtScriptTools in KHTML (see [kdelibs/nokjs](https://github.com/fluxer/kdelibs/tree/nokjs)), notes:
   - JSCell::implementsCall should be investigated it detail
   - reimplement Document and Window objects along with other properties (see [this](http://www.w3schools.com/jsref/dom_obj_document.asp), [this](http://www.w3schools.com/jsref/obj_window.asp), etc.)
 - move find_package() calls to top-level CMake files where possible and cleanup (duplicate lookups, setting up different descriptions, etc.)
 - get rid of KLimitedIODevice, patch: https://gist.github.com/fluxer/3b771b163a6f55b6dd7d (needs testing)
 - support status notifier icons in directory other than */icons for e.g. Steam, patch: https://gist.github.com/fluxer/3ae16dcc9b1a3b107795 (needs discussion, specs do not mention requirement for such thing)
 - rework cookies server and HTTP KIO slave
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