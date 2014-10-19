We want to move to a database for app data: as we integrate TextSecure into Signal storing data in `NSUserDefaults` becomes even less tenable. 

In TextSecure-iOS we currently use [use FMDB on top of SQLCipher](https://github.com/WhisperSystems/TextSecure-iOS/blob/master/TextSecureiOS/Model/TSDatabaseManager.m).
[There is talk about using YapDatabase+SQLCipher](https://github.com/WhisperSystems/Signal-iOS/issues/173). I will do a prototype in a branch using YapDatabase with Signal in our transition. We can thus see if we want to use it for TextSecure. The migration code will be written to be general enough to be used rather to migrate to FMDB+SQLCipher as necessary.

# Overview of areas using default storage in Signal Currently that should be kindly migrated