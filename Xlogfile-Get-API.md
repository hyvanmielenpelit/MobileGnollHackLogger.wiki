## Overview

Xlogfile is a simulated text file on the server containing game data posted to the server. The data comes from the database in reality.

## Get xlogfile

Returns xlogfile.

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
- **Method:** GetAsync()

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


## Get xlogfile with minimum ID limiter

Returns xlogfile entries greater than provided `id`, containing game data posted to the server. The id is a positive long integer, which is the primary key of the game log database table.

### Client Request
- **URL:** `/xlogfile/{id}`
    - {id} is a long integer for the exclusive lower bound for game log ids to return.
    - **Example:** `/xlogfile/4`
        - This returns game logs with id 5 or greater.
- **Method:** Get
- **Headers:**
    - **Range:** Can limit the byte range of returned data.
        - 1 character = 1 byte
        - **Example 1:** `Range: bytes=3000-`
        - **Example 2:** `Range: bytes=3000-5000`'

### Server Code
- **Controller:** LogController
- **Method:** GetAsync(long? id)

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
| Selected gamelogs successfully returned | 200 | Yes | Plain text | Xlogfile entries |
