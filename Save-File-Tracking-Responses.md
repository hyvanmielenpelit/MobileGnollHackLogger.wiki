## Common 
### Login Error Responses

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| User name is missing | 400 | Yes | JSON | Failed model items |
| Password is missing | 400 | Yes | JSON | Failed model items |
| Anti-Forgery Token is missing | 400 | Yes | JSON | Failed model items |
| All model data is missing | 400 | Yes | Plain text | Error |
| User name is missing. | 400 | Yes | Plain text | Error |
| Password is missing | 400 | Yes | Plain text | Error |
| Anti-Forgery Token is missing | 400 | Yes | Plain text | Error |
| Anti-Forgery Token is wrong | 401 | Yes | Plain text | Error |
| User is banned | 423 | Yes | Plain text | Error with user name |
| Error verifying the user: User is null | 500 | Yes | Plain text | Error |
| Error verifying the user: Exception | 500 | Yes | Plain text | Error only, no exception message|
| User requires two-factor authentication (user misconfiguration) | 412 | Yes | Plain text | Error with user name |
| User is locked out | 423 | Yes | Plain text | Error with user name |
| Login failed for user | 403 | Yes | Plain text | Error with user name |
| General exception | 500 | Yes | Plain text | "Exception" |

## Create
### Client Request
- **URL:** `/api/savefiletracking/create`
- **Method:** Post

### Server Code
- **Controller:** SaveFileTrackingController
- **Method:** Create

### Errors

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|

### Successes

| Success | Status Code | Has Message | Format | Message Contents |
|:--------|:-----------:|:-----------:|:------:|:-----------------|

## Use
### Client Request
- **URL:** `/api/savefiletracking/use`
- **Method:** Post

### Server Code
- **Controller:** SaveFileTrackingController
- **Method:** Use

### Errors

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|

### Successes

| Success | Status Code | Has Message | Format | Message Contents |
|:--------|:-----------:|:-----------:|:------:|:-----------------|
