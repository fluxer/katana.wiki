Short list of trivial taks to be done that:

 - fix rare segmentation fault in ark part
 - add 600x400 default ksplash background
 - change default search engine for Konqueror? (replace defaultSearchEngine in kde-baseapps)
 - improve pages transaltion menu from Konqueror, add auto to ???
 - make KDE4_AUTH_HELPER_BACKEND_NAME conditional again ?
 - revise drkonqi pages, translations must be updated
 - make kauth dbus backend verify that the caller is acually authorized instead of always returning true (not a security issue since DBus policies still apply, just not appropariate for the end-user)
 - unhardcode bug reports url from kdelibs/kdeui/widgets/khelpmenu.cpp, possibly usable by distributions and not just DE specifiec