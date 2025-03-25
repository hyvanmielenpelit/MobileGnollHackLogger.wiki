## Get xlogfile

Returns xlogfile containing game data posted to the server.

Xlogfile is a simulated text file on the server. The data comes from the database in reality.

### Client Request
- **URL:** `/xlogfile`
- **Method:** Get
- **Headers:**
    - **Range:** Can limit the byte range of returned data.
        - 1 character = 1 byte
        - **Example 1:** `Range: bytes=3000-`
        - **Example 2:** `Range: bytes=3000-5000`'

### Server Code
- **Controller:** LogController
- **Method:** Get

### Responses

#### Errors

| Error | Status Code | Has Message | Format | Contents | 
|:------|:-----------:|:-----------:|:------:|:---------|
| Range Header bytes min value is not a 64-bit integer | 400 | Yes | Plain text | Error text |
| Range Header bytes max value is not a 64-bit integer | 400 | Yes | Plain text | Error text |
| Range Header bytes max value is less than min value | 416 | Yes | Plain text | Error text |
| Range Header bytes value is malformed. Error when splitting at - | 400 | Yes | Plain text | Error text |
| Range Header bytes field is malformed. Error when splitting at = | 400 | Yes | Plain text | Error text |
| Range Header bytes min value is equal to or greater than the file size. | 416 | Yes | Plain text | Error text |

#### Successes

| Success | Status Code | Has Message | Format | Message Contents |
|:--------|:-----------:|:-----------:|:------:|:-----------------|
| Xlogfile successfully returned | 200 | Yes | Plain text | Xlogfile entries |
