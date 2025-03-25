## Post Game Log

This is the endpoint for posting **game data** and **dumplog files** at the end of a game.

This data can be read from [[xlogfile|Xlogfile Get API]], which is a simulated text file on the server.

### Client Request
- **URL:** `/xlogfile`
- **Method:** Post

### Server Code
- **Controller:** LogController
- **Method:** Post

### Request Fields

#### Normal Post

| Name | Type | Max Length | Required | Contents |
|:-----|:----:|:----------:|:--------:|:---------|
| PlainTextDumpLog | File | N/A | Yes | Plain text dump log |
| HtmlDumpLog | File | N/A | Yes | HTML dump log |
| XLogEntry | string | MAX | Yes | Xlog file entries separated by a tab, each entry in `key=value` format |
| UserName | string | 30 | Yes | User name |
| Password | string | 63 | Yes | Password |
| AntiForgeryToken | string | MAX | Yes | Anti-forgery token from client |

#### Test Connection

| Name | Type | Max Length | Required | Contents |
|:-----|:----:|:----------:|:--------:|:---------|
| PlainTextDumpLog | File | N/A | No | Must be not set |
| HtmlDumpLog | File | N/A | No | Must be not set |
| XLogEntry | string | MAX | No | Must be not set |
| UserName | string | 30 | Yes | User name |
| Password | string | 63 | Yes | Password |
| AntiForgeryToken | string | MAX | Yes | Anti-forgery token from client |


### Responses

#### Errors

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| User name is missing | 400 | Yes | JSON | Failed model items |
| Password is missing | 400 | Yes | JSON | Failed model items |
| Anti-Forgery Token is missing | 400 | Yes | JSON | Failed model items |
| No post model (perhaps data parsing failed) | 400 | No | Empty | Empty |
| User name is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Password is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Anti-Forgery Token is null (perhaps data parsing failed) | 400 | No | Empty | Empty |
| Anti-Forgery Token is wrong | 401 | No | Empty | Empty |
| User is banned | 423 | Yes | Plain text | Error text with user name |
| User is banned from sending GameLog entries | 423 | Yes | Plain text | Error text with user name |
| Error verifying the user: User is null | 500 | Yes | Plain text | Error text |
| Error verifying the user: Exception | 500 | Yes | Plain text | Error text with exception message |
| Plain text dumplog already exists | 409 | No | Empty | Empty |
| HTML dumplog already exists | 409 | No | Empty | Empty |
| Inserted database id is 0 (maybe insertion failed). | 500 | Yes | Plain text | Error text |
| GameLog insertion to database failed. | 410 | No | Empty | Empty |
| GameLog insertion to database failed. General Exception. | 500 | Yes | Plain text | Error text with exception message |
| Test connection failed with missing data | 400 | No | Empty | Empty |
| User requires two-factor authentication (user misconfiguration) | 412 | No | Empty | Empty |
| User is locked out | 423 | No | Empty | Empty |
| Login failed for user | 403 | No | Empty | Empty |
| General exception | 500 | Yes | Plain text | Exception message and inner exception message |

#### Successes

| Success | Status Code | Has Message | Format | Message Contents |
|:--------|:-----------:|:-----------:|:------:|:-----------------|
| GameLog successfully created | 200 | Yes | JSON | DatabaseRowid, TopScoreDisplayIndex, TopScoreIndex, TopScorePageUrl |
| Connection successfully tested | 200 | No | Empty | Empty |
