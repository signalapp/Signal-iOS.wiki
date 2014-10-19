We want to move to a database for app data: as we integrate TextSecure into Signal storing data in `NSUserDefaults` becomes even less tenable. 

In TextSecure-iOS we currently use [use FMDB on top of SQLCipher](https://github.com/WhisperSystems/TextSecure-iOS/blob/master/TextSecureiOS/Model/TSDatabaseManager.m).
[There is talk about using YapDatabase+SQLCipher](https://github.com/WhisperSystems/Signal-iOS/issues/173). I will do a prototype in a branch using YapDatabase with Signal in our transition. We can thus see if we want to use it for TextSecure. The migration code will be written to be general enough to be used rather to migrate to [FMDB+SQLCipher](https://github.com/yapstudios/YapDatabase/wiki/Encryption) as necessary.

Migration code exists in `performUpdateCheck`. We can use this same location to check for a migration. Migration is done by `VersionMigrations` which historically already has migrated the preference/plist->NSUserDefaults. "Preferences were stored in both a preference file and a plist in the documents folder, as a temporary measure, we are going to move all the preferences to the NSUserDefaults preference store, those will be migrated to a SQLCipher-backed database".

## Overview of areas using NSUserDefaults storage in Signal pre-migration 
`VersionMigrations` can be used to migrate. Not all things should be migrated; there is still a place for `NSUserDefaults` for preferences (so that we can use Apple's native preference UI in Settings.app and it makes sense for these methods to remain). Things that will stay in `NSUserDefaults` will be highlighted here.
###Classes/Methods:
`ContactsManager`
* favorite contacts
* known users:
    * is known user store initialized
    * loading known users
    * saving known users
    * clearing known users

`Environment`
* registered?

`PreferencesUtil`
* last ran version
* set and get current version
* get saved phone number directory
* get cached or default desired buffer depth
* get fresh install tutorials enabled
* get contact images enabled
* get autocorrect enabled
* get log history enabled 
* get logging is enabled
* get screen security is enabled
* get encountered revoke push permission

`PropertyListPreferences` (`NSUserDefaults` utility methods)
* clear (`removePersistentDomainForName:appName`)
* `tryGetValueForKey`
* `setValueForKey`

`RecentCallManager` (adding and reading `RecentCall` objects from `NSUserDefaults`)
* save contacts to defaults
* load contacts to defaults