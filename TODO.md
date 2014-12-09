List of taks to be done:

# General
 - make kauth dbus backend verify that the caller is actually authorized instead of always returning true (not a security issue since DBus policies still apply, just not appropariate for the end-user)
 - fix warnings about unused variables in tests, there are lots of them since there are many asserts (Q_ASSERT) which compilers do not threat properly
 - lots of struct <-> class, warnings triggered by clang
 - disable debug by default, lots of spam in ~/.xsession-errors
 - make KCM module for kdebugdialog or at least add it to the applications accessible via the menu
 - remove support for KIconLoader::SizeHuge ? (256x256)
 - do multi-head tests, screen variable in kde-workspace/krunner/interfaces/quicksand/qs_dialog.cpp appears unused but is it?
 - change default Activities to "folder view" to show files in ~/Desktop
 - drop udisks(1) and use udisks2 library instead of DBus API?
 - build, run tests and fix any issues with various release types (Release, RelWithDebInfo, Debug and MinSizeRel)
 - filelight always scans across all (mounted) filesystems in given directory which should not be the case, try scanning /run with something mounted by udisks there
 - notify when download is finished from KGet the same way it is done with KIO
 - remove irrelevant to the project translations reducing the sources and installed size as well as time to build
 -  translations must be updated
    - babelfish
    - drkonqi
    - akregator
    - kfileshare
    - ...
 - port [Juk](https://www.kde.org/applications/multimedia/juk/) which is using Qt3 code
 - make automated adblock filters work again (fetch kde-baseapps and port from KHTML)
 - detect and use host boost when possible for kde-extraapps
 - document API that is not documented
 - pack API docs in HTML format into a repository for use by developers
 - introduce "Defaults" action in KCM dateandtimezone module (kde-workspace) to reset timezone to UTC
 - support libressl?

# Deprecated API in use
- avpicture_deinterlace
- CodeCompletionModelControllerInterface2
- KAction::globalShortcutAllowed
- KActivities::Controller::setActivityEncrypted
- KCategoryDrawer::KCategoryDrawer
- KCategoryDrawerV2::KCategoryDrawerV2
- KDiskFreeSpace to KDiskFreeSpaceInfo
- KFileItemActionPlugin
- KFileItem::extraData
- KFileMetaInfoItem::properties
- KIconLoader::loadIconSet
- KIO::Scheduler::scheduleJob
- KGlobalAccel::allMainComponents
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
- QString KLocale::calendarType

# Tests report from kdelibs as of **29.11.2014**

    The following tests FAILED:
          6 - kdecore-kstandarddirstest (Failed)
         13 - kdecore-kcalendartest (Failed)
         32 - kdecore-kservicetest (OTHER_FAULT)
         45 - kdecore-kmimetype_nomimetypes (OTHER_FAULT)
         47 - kdecore-klibloadertest (Failed)
         49 - kdecore-klocalsocketservertest (Failed)
         86 - kdeui-ktimezonewidget_unittest (Failed)
         87 - kdeui-kiconloader_unittest (Failed)
        146 - plasma-runnercontexttest (Failed)