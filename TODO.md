List of taks to be done:

# General
 - fix KGpg not respecting gpg path set via first run assistant
 - fix warnings about unused variables in tests, there are lots of them since there are many asserts (Q_ASSERT) which compilers do not threat properly
 - lots of struct <-> class, warnings triggered when clang/clang++ is in use
 - disable debug by default, lots of spam in ~/.xsession-errors
 - do multi-head tests, screen variable in kde-workspace/krunner/interfaces/quicksand/qs_dialog.cpp?
 - drop udisks(1) and use udisks2 library instead of DBus API?
 - build, run tests and fix any issues with various release types (Release, RelWithDebInfo, Debug and MinSizeRel)
 - remove irrelevant to the project translations reducing the sources and installed size as well as time to build
 -  translations must be updated
    - babelfish
    - drkonqi
    - akregator
    - kfileshare
    - kdebugconfig, previously kdebugdialog
    - kuassel (fork of quassel)
    - ...
 - port [Juk](https://www.kde.org/applications/multimedia/juk/), [Kamera]() and [KFileReplace](https://www.kde.org/applications/utilities/kfilereplace/) which are using Qt3 code, they are bundled in kde-extraapps
 - detect and use host boost when possible for kde-extraapps
 - document API that is not documented
 - pack API docs in HTML format into a repository for use by developers
 - introduce "Defaults" action in KCM dateandtimezone module (kde-workspace) to reset timezone to UTC
 - http://kde-apps.org/content/show.php/A+single+browser?content=137947
 - improve [Wayland](http://wayland.freedesktop.org/) support

# Deprecated API in use
- Attica::DownloadDescription::isDownloadtypLink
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
- KIO::NetAccess::exists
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
- Poppler::scanForFonts -> Poppler::FontIterator, see http://people.freedesktop.org/~aacid/docs/qt4/classPoppler_1_1FontIterator.html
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