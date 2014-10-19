We want to move to a database for app data: as we integrate TextSecure into Signal storing data in `NSUserDefaults` becomes even less tenable. 

In TextSecure-iOS we currently use [use FMDB on top of SQLCipher](https://github.com/WhisperSystems/TextSecure-iOS/blob/master/TextSecureiOS/Model/TSDatabaseManager.m).
[There is talk about using YapDatabase+SQLCipher](https://github.com/WhisperSystems/Signal-iOS/issues/173). I will do a prototype in a branch using YapDatabase with Signal in our transition. We can thus see if we want to use it for TextSecure. The migration code will be written to be general enough to be used rather to migrate to [FMDB+SQLCipher](https://github.com/yapstudios/YapDatabase/wiki/Encryption) as necessary.

Migration code exists in `performUpdateCheck`. We can use this same location to check for a migration. Migration is done by `VersionMigrations`.

## Overview of areas using NSUserDefaults storage in Signal pre-migration 
`VersionMigrations` can be used to migrate.
###Items:
`ContactsManager`
* favorite contacts
* known users:
    * is known user store initialized
    * loading known users
    * saving known users
    * clearing known users
`Environment`
`PreferencesUtil`
`RecentCallManager`