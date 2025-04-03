## Save File Tracking

Save File Tracking is a process using GnollHack Account, which ensures that save files are **not modified** and **loaded only once**.

It is meant to be used mainly on **Windows** only, where people have easy access to save files.

## Save Files Tracked Successfully

Each game has an integer value, which tells if the game's save files have been succesfully tracked by the GnollHack Account server.

| Value | Meaning |
|:-----:|:--------|
| 0 | Not tracked successfully |
| 1 | Tracked successfully |
| 2 | Not saved or loaded | 

This value, `save_files_tracked_successfully`, starts at **2** for modern ports, i.e. Android, iOS, and Windows. For Linux ASCII and legacy ports, it is always 0.

This value is saved in the save file, but it is also set during the loading of the save file.


## Operating System Security Levels

Operating systems have the following security levels:

`OS_SL` =
- Windows: 0
- Android and iOS: 10
- Linux server: 100 

However, a Linux server doesn't post files to GnollHack Account and doesn't track save files, so it's here only for comparison. A Linux server always writes 100 to the `seclvl` field in `xlogfile`.

## Final Security Level and Server Posting at End of Game

When a game ends, the client calculates the final security level as follows:

`Final_SL = save_files_tracked_successfully + OS_SL`

If the result is **1 or higher**, the game posts results to GnollHack Account and reports `Final_SL` in the `seclvl` field.

## Setting

Save Game Tracking can be enabled in the settings. On Windows, this makes it possible to enable Server Posting. On Android and iOS, it is either optional or disabled.

_Save Game Tracking requires a **GnollHack Account username and password**_, so it is listed in the **Server Posting** section.

## Effect

### Game Saving

When a game is **saved** and:

- Save File Tracking is enabled in the settings
- **`save_files_tracked_successfully` is equal to or greater than 1**

the client requests EncryptedID using the **Create** method in [[Save File Tracking API]]. The required fields are the following:

- The unique Unix TimeStamp of the save file
- Sha256 hash of the save file base64 encoded
- File length in bytes
- GnollHack Account username
- GnollHack Account password
- GnollHack Anti-Forgery token

If it succeeds, the call returns an EncryptedID as a string in the body of the request. The EncryptedID is supposed to be saved in the `save` directory alongside with the save file with the same file name as the save file, but with the `.ghsft` extension (GnollHack Save File Tracking). If this file exists, it tells the client that the save file is tracked by the GnollHack Account server.

Encrypted ID can be safely deleted, which tells the client that the game is no longer tracked by the GnollHack Account server.

### Game Loading

When a game is **loaded**, the client reads the Encrypted ID from the `.ghsft` file. If it succeeds, the client sends a request to use the EncryptedID using the **Use** method of [[Save File Tracking API]]. The required fields are:

- EncryptedID
- The unique Unix TimeStamp of the save file
- Sha256 hash of the save file base64 encoded
- File length in bytes
- GnollHack Account username
- GnollHack Account password
- GnollHack Anti-Forgery token

If the request succeeds, the game is loaded, and the EncryptedID is marked as used in the database. Furthermore, the `.ghsft` file is deleted. Upon successful verification of the EncryptedID and when the `.ghsft` file has been deleted successfully, the loaded game's **`save_files_tracked_successfully` is set to 1**. 

If the use request fails, the game cannot be loaded and it is prompted if the user wants to load it anyways and make it non-eligible for sending to the server. In this case, **`save_files_tracked_successfully` is set to 0**. The user can also choose to **contact support**, which leaves the save game untouched on the disk.

## Tournament Mode

Save Game Tracking must be enabled in the settings on Windows, when playing in the Tournament Mode.

## Backup Save Files

`save_files_tracked_successfully` is loaded from the backup save file.

## Crashes

If a game crashes, and the game is recovered, `save_files_tracked_successfully` is recovered from the checkpoint.

## Save Files from Previous Versions

If a save file from a previous version of GnollHack (which doesn't have Save File Tracking) is loaded, the game will be given `save_files_tracked_successfully` = 1, by default, to make it eligible for server posting.

## Enabling and Disabling Save File Tracking

### Saving

If Save File Tracking is disabled, but the game has `save_files_tracked_successfully` > 0, the game will prompt to automatically enable Save File Tracking before saving. If enabled, the save file will be tracked. If not, the file will not be tracked and saved with `save_files_tracked_successfully` = 0.

### Loading

If Save File Tracking is disabled, games will be loaded with `save_files_tracked_successfully` = 0. However, if `save_files_tracked_successfully` > 0 in the save file (and a corresponding `.ghsft` file is found on the disk), the game will warn about this and offer to automatically enable Save File Tracking before loading. If enabled, the save file will be tracked.