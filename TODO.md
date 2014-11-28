Short list of trivial taks to be done:

# General
 - change default search engine for Konqueror? (replace defaultSearchEngine in kde-baseapps)
 - improve pages transaltion menu from Konqueror, add auto to ???
 - make KDE4_AUTH_HELPER_BACKEND_NAME conditional again ?
 - revise drkonqi pages, translations must be updated
 - make kauth dbus backend verify that the caller is acually authorized instead of always returning true (not a security issue since DBus policies still apply, just not appropariate for the end-user)
 - fix warnings about unused variables in tests, there are lots of them
 - move KFileMetaData to kde-baseapps as it is required there
 - fork oxygen-icons

# Deprecated API in use
- avpicture_deinterlace
- CodeCompletionModelControllerInterface2
- KAction::globalShortcutAllowed
- KActivities::Controller::setActivityEncrypted
- KDiskFreeSpace to KDiskFreeSpaceInfo
- KFileItemActionPlugin
- KIconLoader::loadIconSet
- KCategoryDrawer::KCategoryDrawer
- KCategoryDrawerV2::KCategoryDrawerV2
- KLineEdit::setContextMenuEnabled
- KLocale::setCalendar
- KMimeType::parentMimeType
- KTabWidget::tabCloseActivatePrevious
- KUrlRequester::setPath to KUrlRequester::setUrl(KUrl(path)),
    - http://api.kde.org/4.x-api/kdelibs-apidocs/kio/html/classKUrlRequester.html
- KWebView::selectionClipboardUrlPasted
- PasswordDialog
    - http://api.kde.org/4.0-api/kdelibs-apidocs/kio/html/classKIO_1_1PasswordDialog.html
    - kdelibs.git/kio/kio/passworddialog.cpp
- Phonon::MediaSource::MediaSource
- Plasma::Wallpaper::urlDropped
- Plasma::WindowEffects::markAsDashboard
- Plasma::PackageStructure::setContentsPrefix
- ProviderInfoList
    - kde-workspace.git/plasma/generic/runners/webshortcuts/webshortcutrunner.cpp