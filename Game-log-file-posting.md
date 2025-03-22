## Client Request
- **URL:** `/xlogfile`
- **Method:** Post

## Server Code
- **Controller:** LogController
- **Method:** Post

## Responses

### Errors

| Error | Status Code | Has Message | Format | Contents | 
|:-----:|:-----------:|:-----------:|:------:|:--------:|
| User name is missing | 400 | Yes | JSON | Failed model items |
| Password is missing | 400 | Yes | JSON | Failed model items |
| Anti-Forgery Token is missing | 400 | Yes | JSON | Failed model items |
| No post model (perhaps data parsing failed) | 400 | No | Empty | Empty |
| User name is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Password is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Anti-Forgery Token is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Anti-Forgery Token is wrong | 401 | No | Empty | Empty |
| User is banned | 423 | Yes | Plain text | Error with user name |
| User is banned from sending GameLog entries | 423 | Yes | Plain text | Error with user name |
| Error verifying the user. User is null. | 500 | Yes | Plain text | Error |
| Error verifying the user. Esception. | 500 | Yes | Plain text | Error with exception message |
| Plain text dumplog already exists. | 409 | No | Empty | Empty |
| HTML dumplog already exists. | 409 | No | Empty | Empty |
| Inserted database id is 0 (maybe insertion failed). | 500 | Yes | Plain text | Error |
| GameLog insertion to database failed. | 410 | No | Empty | Empty |
| GameLog insertion to database failed. General Exception. | 500 | Yes | Plain text | Error with exception message |
| Test connection failed with missing data | 400 | No | Empty | Empty |
| User requires two-factor authentication (user misconfiguration) | 412 | No | Empty | Empty |
| User is locked out. | 423 | No | Empty | Empty |
| Login failed for user. | 403 | No | Empty | Empty |
| General exception. | 500 | Yes | Plain text | Exception message and inner exception message |

### Success

| Success | Status Code | Has Response Message | Response Message Format | Response Message Contents |
|:-----:|:-----------:|:-------------:|:-------------:|:-------------:|
| GameLog successfully created | 200 | Yes | JSON | DatabaseRowid, TopScoreDisplayIndex, TopScoreIndex, TopScorePageUrl |
| Connection successfully tested | 200 | No | Empty | Empty |
