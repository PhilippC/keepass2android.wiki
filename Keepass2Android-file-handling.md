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
 - Files through Storage Access Framework ("Android file browser"): Storage Access Framework is a powerful interface which allows any app on Android to access files which are provided by the Android OS or so-called Content Providers. Cloud apps like OneDrive can serve as Content Providers, helping apps to access the cloud. This is a great concept. Unfortunately, the implementation is often not that great:
   * Not all Cloud apps (e.g. Dropbox) can be used as Storage Access Frame Content Provider. 
   * Many Content Providers store cache copies of the files in a local cache, but are not able to resolve conflicts. This might then result in "database (conflicted).kdbx" copies or things like this.
   * An app needs to request a persistent link to the file, but even if that is granted, the link may break in many cases. The user then needs to re-open the file.
 - Built-in Web Protocols & Cloud Providers (only available in the regular version "Keepass2Android" <img src="https://raw.githubusercontent.com/PhilippC/keepass2android/refs/heads/master/graphics/launcher_icon/Logo-green.svg" width="16" />)
   * Keepass2Android has built-in support for several web protocols like SFTP, WebDav etc. as well as support for third-party clouds like Google Drive, OneDrive, Dropbox, pCloud, nextcloud any many more. The overall usage experience is best if you can use one of these.

## Keepass2Android's built-in caching

(TBD)