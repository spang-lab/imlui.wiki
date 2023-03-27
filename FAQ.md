# How to add new datasets?

There are currently three different ways to add new datasets to imlui. Method 1 and 2 require access to `imlui_config.yml` (see section [Configuration](#configuration)), i.e. they are only available for imlui hosters, but not for mere imlui users. Method 3 requires a user to upload its dataset into imlui's data storage. Therefore, if you are prohibited by law from uploading your data to third-party servers, hosting your own imlui instance might be your only option. For details regarding imlui's security mechanisms for protecting your data please see section [Data Storage](#data-storage).

# How to merge user accounts?

If a user logs in via different authentication mechanisms, e.g. once via *Sign in with Google* and once via *Sign in with username/password* two separate accounts are created. In the following we assume, that the first created account has received user ID *uid1* and the second account has received user ID *uid2*. To merge those accounts later on, login as uid1 and click on `Settings` > `Profile` > `Merge Account`. Then either uid2 as ID of your second user account. Afterwards you will be prompted to login via the preferred login method of uid2. After completing the login process, your two accounts will be merged, i.e:

1. All permissions granted to uid2 will be granted to uid1
2. All profile information available for uid2, but missing for uid1, will be copied to uid1
3. Profile information that is different between uid1 and uid2, will be kept as is, unless checkbox *overwrite current profile information* was checked (in this case the version from uid2 will be used to overwrite the uid1 version)
4. The entry for uid2 in table `users` gets deleted.

# What happens when the imlui server is started?

🛠️TODO

# What happens when a user connects to the imlui server?

🛠️TODO
