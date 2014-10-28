The storage layer of Signal 2.0 is going to be a SQLCipher encrypted SQLite database. For convenience, YapDatabase will be used for easy access to objects.

The passphrase of the YapDatabase will be generated at install time and stored in the KeyChain. Users can at any time set their own password in the settings. 

The YapDatabase shouldn't be backed up to iCloud in any case.