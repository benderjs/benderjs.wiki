- [`/tests`](https://github.com/benderjs/benderjs/wiki/Requests#tests)
- [`/<testDirectoryPath>/`](https://github.com/benderjs/benderjs/wiki/Requests#testdirectorypath)
- [`/<basePath>/<testID>`](https://github.com/benderjs/benderjs/wiki/Requests#basepathtestid)
- [`/<basePath>/<filePath>`](https://github.com/benderjs/benderjs/wiki/Requests#basepathfilepath)
- [`/jobs`](https://github.com/benderjs/benderjs/wiki/Requests#jobs)
- [POST:`/jobs`](https://github.com/benderjs/benderjs/wiki/Requests#postjobs)
- [`/jobs/<jobID>`](https://github.com/benderjs/benderjs/wiki/Requests#jobsjobid)
- [PUT:`/jobs/<jobID>`](https://github.com/benderjs/benderjs/wiki/Requests#putjobsjobid)
- [DELETE:`/jobs/<jobID>`](https://github.com/benderjs/benderjs/wiki/Requests#deletejobsjobid)
- [`/jobs/<jobID>/restart`](https://github.com/benderjs/benderjs/wiki/Requests#jobsjobidrestart)
- [`/jobs/<jobID>/tests/<testID/testFile>`](https://github.com/benderjs/benderjs/wiki/Requests#jobsjobidteststestidtestfile)
- [`/jobs/<jobID>/apps/<filePath>`](https://github.com/benderjs/benderjs/wiki/Requests#jobsjobidappsfilepath)
- [`/capture/<mode>`](https://github.com/benderjs/benderjs/wiki/Requests#capturemode)
- [`/clients/<UUID>`](https://github.com/benderjs/benderjs/wiki/Requests#clientsuuid)
- [`/apps/<appID>/<filePath>`](https://github.com/benderjs/benderjs/wiki/Requests#appsappidfilepath)
- [`/plugins/<filePath>`](https://github.com/benderjs/benderjs/wiki/Requests#pluginsfilepath)

## Host

By default Bender's server listens on `http://localhost:1030`.

You can customize that using [command line arguments](https://github.com/benderjs/benderjs/wiki/Command-line#server-run) added to `bender server run` and `bender server start` commands.

## Requests

In below URLs the host part is omitted for sake of simplicity.
The type of the request is `GET` unless otherwise specified.

### `/tests`

Returns a JSON Object containing a list of all of the tests available.

Example:
```javascript
// GET /tests
{
    "test": [
        {
            "id": "tests/html",
            "group": "Core",
            "tags": [
                "tests",
                "html"
            ]
        },
        {
            "id": "tests/script",
            "group": "Core",
            "tags": [
                "tests",
                "script"
            ]
        },

        ...
    ]
}
```

### `/<testDirectoryPath>/`

Redirects to the Dashboard's tests list with a test filter applied to it.

Example:
`/foo/bar/baz/` redirects to `/#tests/baz`

### `/<basePath>/<testID>`

Opens a test page with given `testID`. If all of the `basePath`s in the project are the same, the first part of the URL will be omitted.

### `/<basePath>/<filePath>`

Returns a file located in the test group directory. If the `filePath` matches a `testID`, it will redirect to a test page. If all of the `basePath`s in the project are the same, the first part of the URL is omitted.

### `/jobs`

Returns a JSON Object containing a list of all of the jobs available. The results of each job are grouped by a browser's version.

Example:
```javascript
{
    "job": [
        {
            "browsers": [
                "chrome"
            ],
            "description": "",
            "created": 1405671598414,
            "filter": [],
            "id": "oh2y9k6pLz1KCCYa",
            "results": [
                {
                    "name": "chrome",
                    "version": 0,
                    "jobId": "oh2y9k6pLz1KCCYa",
                    "status": 2,
                    "retries": 0,
                    "started": 1405671604066,
                    "duration": 14,
                    "total": 2,
                    "testedVersion": 35,
                    "testedUA": "Chrome 35.0.1916 / Linux"
                }
            ]
        }
    ]
}
```
### POST:`/jobs`

Creates a new job.

**Params:**

- `browsers` - a list of the browser IDs
- `tests` - a list of the test IDs 
- `description` - a description of a job
- `filter` - a list of tags used to filter the test list while creating this job

Returns a JSON object containing success status and a new job's ID.

Example:
```javascript
// POST request:
{
    description: 'foo',
    browsers: [ 'chrome', 'firefox' ]
}

// Response:
{
    success: true,
    id: 'AYIlcxZa1i1nhLox'
}
```
### `/jobs/<jobID>`

Returns a JSON Object containing all of the details for a given job ID.

Example:
```javascript
{
    "browsers": [
        {
            "name": "chrome",
            "version": 0
        }
    ],
    "description": "",
    "created": 1405671598414,
    "filter": [],
    "tasks": [
        {
            "id": "tests/html",
            "_id": "WNOOB6Il7pwk6pUG",
            "jobId": "oh2y9k6pLz1KCCYa",
            "results": [
                {
                    "name": "chrome",
                    "version": 0,
                    "jobId": "oh2y9k6pLz1KCCYa",
                    "status": 2,
                    "retries": 0,
                    "started": 1405671604066,
                    "duration": 5,
                    "total": 2,
                    "testedVersion": 35,
                    "testedUA": "Chrome 35.0.1916 / Linux"
                }
            ]
        }
    ],
    "id": "oh2y9k6pLz1KCCYa"
}
```
### PUT:`/jobs/<jobID>`

Edits an existing job.

**Params:**

- *String* `description` - a new description for a job
- *Array* `browsers` - a new list of a job's browsers names

Returns a JSON Object containing modified job's data.

### DELETE:`/jobs/<jobID>`

Removes a job with given `jobID`.

Returns a JSON object containing success status and a deleted job's ID.

Example:
```javascript
{
    success: true,
    id: 'AYIlcxZa1i1nhLox'
}
```
### `/jobs/<jobID>/restart`

Restarts a job with given `jobID`. This will reset all of the results for this job.

Returns a JSON object containing success status and a restarted job's ID.

Example:
```javascript
{
    success: true,
    id: 'AYIlcxZa1i1nhLox'
}
```

### `/jobs/<jobID>/tests/<testID/testFile>`

Get a test page or a test's file from the snapshot stored in a job with given `jobID`.

### `/jobs/<jobID>/apps/<filePath>`

Get an applications' file from the shapshot stored in a job with given `jobID`. This works only for applications stored locally - proxied application won't be stored in a snapshot.

### `/capture/<mode>`

Redirects to a client's capture page (see below).

Available modes:
- **manual** - client will accept manual tests only
- **unit** - client will accept unit (automatic) tests only
- **all** - client will accept all kinds of tests

The **unit** mode will be used if none was provided.

### `/clients/<UUID>`

Client's capture page. It's used to execute tests from the jobs.

### `/apps/<appID>/<filePath>`

Returns a file for an application with a given `appID`.

### `/plugins/<filePath>`

Returns a file for a plugin.
