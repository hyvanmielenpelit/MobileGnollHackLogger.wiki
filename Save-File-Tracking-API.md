## Create
### Client Request
- **URL:** `/api/savefiletracking/create`
- **Method:** Post

### Server Code
- **Controller:** SaveFileTrackingController
- **Method:** Create

### Request Fields

| Name | Type | Max Length | Required | Contents |
|:-----|:----:|:----------:|:--------:|:---------|
| TimeStamp | long | N/A | Yes | Unix time stamp of saved game |
| Sha256 | string | MAX | Yes | Sha256 of saved game base64 encoded |
| FileLength | long | N/A | Yes | File length of saved game in bytes |
| UserName | string | 30 | Yes | User name |
| Password | string | 63 | Yes | Password |
| AntiForgeryToken | string | MAX | Yes | Anti-forgery token from client |

### Error Responses

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| Duplicate User Name and Time Stamp | 409 | Yes | Plain text | Error text with sent User Name and Time Stamp |
| Sha256 is empty | 400 | Yes | Plain text | Error text |
| Sha256 is not 32 bytes long | 400 | Yes | Plain text | Error text |
| Error parsing Sha256 from Base64 string | 400 | Yes | Plain text | Error text |
| File length is non-positive | 400 | Yes | Plain text | Error text with sent File Length |
| Inserted database Id is 0 (insertion failed) | 500 | Yes | Plain text | Error text |
| SaveFileTracking insertion to database ended in an exception | 500 | Yes | Plain text | Error text without exception details |

### Success Responses

| Success | Status Code | Has Message | Format | Contents |
|:--------|:-----------:|:-----------:|:------:|:---------|
| SaveFileTracking successfully inserted to database | 200 | Yes | Plain text | Encrypted database Id |

## Use
### Client Request
- **URL:** `/api/savefiletracking/use`
- **Method:** Post

### Server Code
- **Controller:** SaveFileTrackingController
- **Method:** Use

### Request Fields

| Name | Type | Max Length | Required | Contents |
|:-----|:----:|:----------:|:--------:|:---------|
| EncryptedId | string | MAX | Yes | EncryptedId of SaveFileTracking returned from `create` |
| TimeStamp | long | N/A | Yes | Unix time stamp of saved game |
| Sha256 | string | MAX | Yes | Sha256 of saved game base64 encoded |
| FileLength | long | N/A | Yes | File length of saved game in bytes |
| UserName | string | 30 | Yes | User name |
| Password | string | 63 | Yes | Password |
| AntiForgeryToken | string | MAX | Yes | Anti-forgery token from client |

### Error Responses

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| Sent Time Stamp is non-positive | 400 | Yes | Plain text | Error text |
| Encrypted Id is empty | 400 | Yes | Plain text | Error text |
| Decryption of Encrypted Id failed | 500 | Yes | Plain text | Error text without Exception details |
| Decrypted content is invalid | 400 | Yes | Plain text | Error text without Id details |
| Sha256 is empty | 400 | Yes | Plain text | Error text |
| Sha256 is not 32 bytes long | 400 | Yes | Plain text | Error text |
| Error parsing Sha256 from Base64 string | 400 | Yes | Plain text | Error text |
| File length is non-positive | 400 | Yes | Plain text | Error text with sent File Length |
| Inserted database Id is 0 (insertion failed) | 500 | Yes | Plain text | Error text |
| SaveFileTracking insertion to database ended in an exception | 500 | Yes | Plain text | Error text without Exception details |
| SaveFileTracking with sent Id not found in database | 410 | Yes | Plain text | Error text without Encrypted Id |
| Time Stamp is not correct | 403 | Yes | Plain text | Error text with sent Time Stamp |
| SaveFileTracking already used | 409 | Yes | Plain text | Error text |
| File Length not set in database | 403 | Yes | Plain text | Error text |
| Sent File Length is not positive | 400 | Yes | Plain text | Error text with File Length |
| File Lengths do not match | 403 | Yes | Plain text | Error text |
| Sha256 not set in database | 403 | Yes | Plain text | Error text |
| Sha256 not sent | 400 | Yes | Plain text | Error text |
| Sha256 hashes do not match | 403 | Yes | Plain text | Error text |
| AspNetUserId is null in database | 500 | Yes | Plain text | Error text |
| AspNetUser not found | 500 | Yes | Plain text | Error text |
| User Names do not match | 403 | Yes | Plain text | Error text |
| SaveFileTracking use failed in exception | 500 | Yes | Plain text | Error text without exception details|

### Success Responses

| Success | Status Code | Has Message | Format | Contents |
|:--------|:-----------:|:-----------:|:------:|:---------|
| SaveFileTracking use succeeded | 200 | No | Empty | Empty |

## Common 
### Login Error Responses

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| User name is missing | 400 | Yes | JSON | Failed model items |
| Password is missing | 400 | Yes | JSON | Failed model items |
| Anti-Forgery Token is missing | 400 | Yes | JSON | Failed model items |
| All model data is missing | 400 | Yes | Plain text | Error text |
| User name is missing. | 400 | Yes | Plain text | Error text |
| Password is missing | 400 | Yes | Plain text | Error text |
| Anti-Forgery Token is missing | 400 | Yes | Plain text | Error text |
| Anti-Forgery Token is wrong | 401 | Yes | Plain text | Error text |
| User is banned | 423 | Yes | Plain text | Error with user name text |
| Error verifying the user: User is null | 500 | Yes | Plain text | Error text |
| Error verifying the user: Exception | 500 | Yes | Plain text | Error text only, no exception message|
| User requires two-factor authentication (user misconfiguration) | 412 | Yes | Plain text | Error with user name |
| User is locked out | 423 | Yes | Plain text | Error text with user name |
| Login failed for user | 403 | Yes | Plain text | Error text with user name |
| General exception | 500 | Yes | Plain text | Text: "Exception", no exception details |
