It is important to understand that Keepass2Android, as any KeePass client, stores your password entries in an encrypted file (.kdbx). This gives you a lot of control about where to store and how to handle your data. But with great control comes great responsibility:

* Make sure that your database files are backed up on a regular basis. 
* Having the file in several synchronized places is **not a backup**. If a file is overwritten with garbage, you will have the garbage synced to all devices quickly!
* Make sure that your database files are not leaked to servers where you don't want them to be. (Sure, the data is encrypted, but keep the files private, anyway.)

Keepass2Android does not tell you where to keep your database. Different users have different needs and will make different choices. Here are some examples. There are many more options if these don't suit your needs.

## Example setups

### Database in the cloud (e.g. Google Drive, Dropbox, OneDrive, pCloud etc.)

This option is the easiest and most robust option for many users.

Pros: 
 * Keepass2Android comes with integrated support for the major cloud services
 * Synchronization works on different platforms (e.g. mobile, PC)
 * Cloud providers usually have automatic backups
 * Many cloud providers allow to share .kdbx files with friends, family and colleagues (works nicely with Autoopen)  

Cons:
 * The files are stored on servers you cannot control, potentially in countries with laws that might not protect your data as well as you might want to.

### Personal server or Windows file share in local network

You can set up a server in your own local network, e.g. at home, e.g. a SFTP server. 

Pros: 
* Your database is only stored on your own machines.
* Backup of the database is included in the backup of your server data. (Hopefully you have that!

Cons:
* Synchronization is only possible when you are in that local network. This might not be an issue during a work week, but maybe when you are on a vacation?
* Needs some expertise to set up.

### Database just on the phone

The database might be stored as a "true local" file (when created using Create database in KP2A) or opened through the Android file browser. The file is never transmitted over the network.

Pros:
 * Simple setup. No need to setup synchronization

Cons: 
 * Passwords not accessible on other devices
 * Database backup hard to automate.
   * You can use a third-party tool like FolderSync to synchronize the database to a remote location. But then the file is no longer "local only", unless you regularly plug in an external storage device just for the backup. That works, but it tedious.
   * You can select Settings - Export - Database - kdbx on a regular basis. But this is easy to forget. 

## File access basics

Before choosing an option for yourself, please understand the differences between the different file access methods:
 - Local files: In recent Android versions, only files in the app directory can be treated as local files. Local file access works well, but has some cons as described above.
 - File through ACTION_GET_CONTENT: This is only supported on old Android versions. Shows as "Open with external app".
 - Files through Storage Access Framework ("Android file browser"): Storage Access Framework is a powerful interface which allows any app on Android to access files which are provided by the Android OS or so-called Content Providers. Cloud apps like OneDrive can serve as Content Providers, helping apps to access the cloud. This is a great concept. Unfortunately, the implementation is often not that great:
   * Not all Cloud apps (e.g. Dropbox) can be used as Storage Access Frame Content Provider. 
   * Many Content Providers store cache copies of the files in a local cache, but are not able to resolve conflicts. This might then result in "database (conflicted).kdbx" copies or things like this.
   * An app needs to request a persistent link to the file, but even if that is granted, the link may break in many cases. The user then needs to re-open the file.
 - Built-in Web Protocols & Cloud Providers (only available in the regular version "Keepass2Android" <img src="https://raw.githubusercontent.com/PhilippC/keepass2android/refs/heads/master/graphics/launcher_icon/Logo-green.svg" width="16" />)
   * Keepass2Android has built-in support for several web protocols like SFTP, WebDav etc. as well as support for third-party clouds like Google Drive, OneDrive, Dropbox, pCloud, nextcloud any many more. The overall usage experience is best if you can use one of these.

How do you know which one is used? When you open a file in KP2A, you see the full path:
 * If the path starts with `/`, it is a local file.
 * If the path starts with `content://`, it is using Storage Access Framework. Note that KP2A tries to take a persistable Uri permission, but that might work or not depending on the content provider.
 * If the path starts with a scheme other than `content://`, e.g. `https://̀ , `ftps://`, `gdrive://`, etc., KP2A will use a built-in file access implementation.

Using a local file is currently only possible if you create the database with KP2A in its "external files directory". You can do this by selecting "Creating database". For using Storage access framework, select "Open database" on the file selection screen inside Keepass2Android, then select "System file picker" (might also be translated more like "Android file browser"). This opens the standard Android file browser which allows to select content providers like Google Drive, usually after opening the "burger menu". In order to use a built-in file storage implementation, select Open database and select any method other than System file picker.

![](filesync/insync.svg)

## Safe database writing and conflict handling

This section describes the general behavior when saving a file, no matter if Keepass2Android uses its caching mechanism ([see below](#file-caching)) or not.

Whenever Keepass2Android loads a database, it stores a hash value of the data loaded. When the database is saved later (because of changes made to it), the existing file is not overwritten immediately (unless the user disabled "Check for changes" in the app settings under "File handling"). Instead, the file is loaded once again and the contents are compared to the hash version from the time of loading the database first.

If the file hasn't changed, it can be overwritten safely. If the file has changed, Keepass2Android needs to merge the changes in the file with the changes made in the app (which are currently only "in memory"). The app will show a prompt whether the user wants to overwrite the changes in the file, merge both changes or cancel saving. The merging is the same algorithm as in [KeePass2](https://keepass.info/help/v2/sync.html) or [KeePassXC](https://keepassxc.org/docs/KeePassXC_UserGuide#_merging_databases).

### File transactions

Writing a file to disk or over network is often not atomic transaction, but there are many bytes written sequentially. If this process is interrupted (e.g. because network connection is interrupted, phone runs out of battery...), the file is saved partially only. This renders it completely invalid and corrupt.

To avoid this, Keepass2Android tries to use File transactions when possible, i.e. the save operation should either succeed or not touch the file. How this can be achieved depends largely on the type of file storage in use. 

* Storage Access Framework: File transactions are not (cannot be) implemented in Keepass2Android. The content provider needs to take care of safely updating data.
* Local files, FTP, FTPS, WebDav: File is written/uploaded to a temporary file first. When upload is complete, the temporary file is renamed to the actual name.
* Mega: File is written/uploaded to a temporary file first. When upload is complete, the previous file is deleted, then the temporary file is renamed to the actual name. This is not strictly "atomic". If renaming fails, your database is no longer where it should be. You can restore all data by renaming the temporary file manually (should happen very rarely, of course).
* OneDrive, Google Drive, Dropbox, pCloud: transaction write not explcitly implemented. this is handled by the SDK/Cloud API.


## File caching

Keepass2Android aims to make the synchronization experience as good as possible. An integral part of these efforts is the built-in caching of files. Caching is enabled by default for all kinds of file access except local files. The reason for caching Storage Access Framework files is that some content providers do not use their own cache and might not be able to provide data while the device is offline. Even if a local file was selected through Storage Access Framework, the cache doesn't do any harm (except for a small performance penalty). This section describes the app's behavior with the cache enabled.

Let's assume the user stores their database in some cloud and are using a built-in implementation of accessing this cloud (e.g. OneDrive etc.). We want to make sure that

* the user can open the database even while the device is not connected to the internet
* the user can make changes to the database even while the device is not connected to the internet. It should be possible that changes are uploaded later.
* conflicts are resolved if the database was modified while the device was offline and changes were made on the device as well.

All this can be achieved with the implemented caching and conflict handling.

### Cache location

When KP2A reads a file, it stores a cache copy of that file inside the "NoBackup Files Directory". This is an internal folder (i.e. Android ensures that no other app has access to the file) which is excluded from the phone backup. (Reason for NoBackup choice: Database files should not be backed up without the user knowing.). When KP2A creates the copy, this version is the "base version". KP2A stores a hash of the base version.

### Clearing the cache

The cache is cleared when caching is disabled in the app settings.

### Writing to a file with cache data

The caching mechanism does not change the safe file handling and conflict resolution as described [above](#safe-database-writing-and-conflict-handling). Whenever a file is (over)written, first the internal cache is written to. After this, the app tries to write the actual file. If this fails, the user is notified but the write is still treated as success. (If the user is currently offline, everything is ok: The data is saved. They just need to trigger a synchronization process later.)

### Loading a file with cache data

If the cached file is the same as the base version of the file, the app tries to load the file from the remote location. If this fails, the cached content is returned and the user is notified about this.

If the cached file is different from the base version, the app checks if the remote file is the same as the base version. If it is, the remote file is updated to be the same as the cached file (the user made a change which is now uploaded). If the remote file has been changed as well, there is a conflict. The app resolved conflicts only when saving, thus it returns the local data and notifies the user that they should save the file to resolve the conflict.

## Possible data flows

### Transfering a change from a PC through the cloud to mobile

![data flow diagram for transfering a change from the PC to the mobile](filesync/transfer-change-pc-cloud-mobile.svg)

### Resolving a conflict in Keepass2Android with a file on the PC

![data flow diagram with conflict resolution and a file on the pc](filesync/resolve-conflict.svg)

### Resolving a conflict in Keepass2Android without a file stored on the PC

![data flow diagram with conflict resolution](filesync/resolve-conflict-without-pc-file.svg)

### Unresolvable conflict when using Storage Access Framework (`content://`)
![data flow diagram where a conflict cannot be resolved due to Storage Access Framework](filesync/conflict-with-SAF.svg)
