## Concepts

### Save Files Tracked Successfully

Each game has a integer value, which tells if the game's save files have been succesfully tracked by GnollHack account server.

| Value | Meaning |
|:-----:|:--------|
| 0 | Not tracked successfully |
| 1 | Tracked successfully |
| 2 | Not saved or loaded | 

This value, `save_files_tracked_successfully` starts at 2.


### Security Level (SL)

A GnollHack client has a security level based on:

- Operating System
- GnollHack security settings

### Operating System Security Levels

A game starts at the following security levels based on the operating system:

- Windows: 0
- Android and iOS: 10
- Linux server: 100 

### Server Posting at End of Game

When a game ends, the client checks the final security level as follows:

Final SL = 

- Windows: save_files_tracked_successfully
- Android, iOS: SL (=10)

If the result is **1 or higher**, the game posts results to GnollHack Account and reports Final SL in seclvl field.

## Save Game Tracking 

### Setting

Save Game Tracking can be enabled in the settings and it increases the minimum security level to 1. This makes it possible to enable Server Posting. Save Game Tracking requires a GnollHack Account username and password.

### Effect

#### 1. Create EncryptedID using Save File Tracking Create Method

When a game is **saved** and if **save_files_tracked_succesfully is equal or greater than 1**, the client requests an online token using the **Create** method in [[Save File Tracking API]]. If it succeeds, the call returns an EncryptedID as a string in the body of the request. The EncryptedID is supposed to be saved in the `save` directory alongside with the game file with the same file name as the save file, but with `.online` ending or similar. This file tells the client that the saved game is tracked by the GnollHack Account server.

Encrypted ID can be savely deleted, which tells the client that the game is no longer tracked by the GnollHack Account server.

#### 2. Use EncryptedID using Save File Tracking Use Method

When a game is **loaded**, the client reads the Encrypted ID from the `.online` file. If it succeeds, the client sends a request to use the EncryptedID using the **Use** method of [[Save File Tracking API]]. If the request succeeds, the game is loaded, and the EncryptedID is marked as used in the database. Upon successful verification of EncryptedID, the loaded game's **save_files_tracked_successfully is set to 1**. 

If the use request fails, the game cannot be loaded and it is prompted if the user wants to make it non-eligible for sending to the server. In this case, **save_files_tracked_succesfully is set to 0**. The user can also choose to **contact support**, which leaves the save game untouched on the disk.