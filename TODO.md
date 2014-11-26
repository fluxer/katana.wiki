Short list of trivial taks to be done:

# General
 - change default search engine for Konqueror? (replace defaultSearchEngine in kde-baseapps)
 - improve pages transaltion menu from Konqueror, add auto to ???
 - make KDE4_AUTH_HELPER_BACKEND_NAME conditional again ?
 - revise drkonqi pages, translations must be updated
 - make kauth dbus backend verify that the caller is acually authorized instead of always returning true (not a security issue since DBus policies still apply, just not appropariate for the end-user)
 - fix warnings about unused variables in tests, there are lots of them
 - bundle libkscreen and kscreen with kde-extraapps
 - move KFileMetaData to kde-baseapps as it is required there

# Deprecated API in use
- KUrlRequester::setPath to KUrlRequester::setUrl(KUrl(path)),
    - http://api.kde.org/4.x-api/kdelibs-apidocs/kio/html/classKUrlRequester.html
- KDiskFreeSpace to KDiskFreeSpaceInfo
- CodeCompletionModelControllerInterface2
- Plasma::Wallpaper::urlDropped
- Plasma::WindowEffects::markAsDashboard
- KTabWidget::tabCloseActivatePrevious
- PasswordDialog
    - http://api.kde.org/4.0-api/kdelibs-apidocs/kio/html/classKIO_1_1PasswordDialog.html
- kdelibs.git/kio/kio/passworddialog.cpp
- KWebView::selectionClipboardUrlPasted
- ProviderInfoList
    - kde-workspace.git/plasma/generic/runners/webshortcuts/webshortcutrunner.cpp
- KFileItemActionPlugin
- KIconLoader::loadIconSet
- KCategoryDrawer::KCategoryDrawer
- KActivities::Controller::setActivityEncrypted
- KMimeType::parentMimeType
- KCategoryDrawer::KCategoryDrawer
- KAction::globalShortcutAllowed
- KLineEdit::setContextMenuEnabled
- KLocale::setCalendar
- Phonon::MediaSource::MediaSource
- KCategoryDrawer::KCategoryDrawer
- avpicture_deinterlace
    - https://patches.libav.org/patch/45449/
- KeySym
    - kdelibs/kdeui/util/kkeyserver_x11.cpp