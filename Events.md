## `dashboard:register`

Triggers when a dashboard connects to Bender's server.

**Params:** 
- *String* `socketId` - ID of the dashboard's socket e.g. `MYz2wlBEHH46vKJYAAAC`

## `dashboard:disconnect`

Triggers when a dashboard connects from Bender's server.

**Params:** 
- *String* `socketId` - ID of the dashboard's socket e.g. `MYz2wlBEHH46vKJYAAAC`

## `client:register`

Triggers when a client(browser) connects to Bender server.

**Params:**
- *Object* `client` - client details
- *String* `client.id` - ID of the client e.g. `82b3810b-d80e-49bb-834e-354aab53b33a`
- *String* `client.ua` - client's User Agent e.g. `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36`
- *String* `client.addr` - client's address e.g. `192.168.1.5:1030`

## `client:change`

Triggers when a property `ready` of a client(a browser) changes.

**Params:**
- *Object* `client` - client details
- *String* `client.id` - ID of the client e.g. `82b3810b-d80e-49bb-834e-354aab53b33a`
- *String* `client.ua` - client's User Agent e.g. `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36`
- *String* `client.addr` - client's address e.g. `192.168.1.5:1030`
- *String* `client.browser` - name of the client's browser e.g. `chrome`
- *String* `client.version` - major version of the client's browser e.g. `35`
- *Boolean* `client.ready` - client's ready state

## `client:fetch`

Triggers when a connected client asks for a test file

**Params:**
- *Object* `client` - client object
- *String* `client.id` - ID of the client e.g. `82b3810b-d80e-49bb-834e-354aab53b33a`
- *String* `client.ua` - client's User Agent e.g. `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36`
- *String* `client.addr` - client's address e.g. `192.168.1.5:1030`
- *String* `client.browser` - name of the client's browser e.g. `chrome`
- *String* `client.version` - major version of the client's browser e.g. `35`
- *Boolean* `client.ready` - client's ready state
- *Function* `callback` - callback function that accepts test for a client and triggers a callback on client's side, **used internally - do not execute!**

## `client:result`

Triggers when client completes a single test/spec(in Jasmine).

**Params:**
- *Object* `result` - test result object
- *Object* `result.client` - client object, same as in the `client:fetch` event
- *String* `result.name` - name of a test e.g. `test foo bar`
- *String* `result.module` - name of test's parent, could be a QUnit module's name, Jamsine's `describe` name or just ID of a test file e.g. `tests/test/1`
- *Boolean* `result.success` - test success flag
- *Number* `result.duration` - test duration, in milliseconds
- *Boolean* `result.ignored` - ignored test flag
- *String* `result.error` - test error message, if any

## `client:complete`

Triggers when a client completes a whole test file

**Params:**
- *Object* `result` - test result object
- *Object* `result.client` - client object, same as in the `client:fetch` event
- *String* `result.tbId - ID of a browser's task, used by the database e.g. `Z3kaJUnrLT3RAcvP`
- *String* `result.jobId - ID of a job, used by the database e.g. `9wEVoMWRKAXwJe9C`
- *Boolean* `result.success` - test success flag
- *Number* `result.duration` - test duration, in milliseconds
- *Boolean* `result.ignored` - ignored test flag
- *Array* `result.results` - array of results of every test/spec in the file (results look similar to `client:result` event's data)

## `client:error`

Triggers when an error occurs on a client's side.

**Params:**
- *String* `message` - Error message

## `client:log`

Triggers when a client logs a message.

**Params:**
- *String* `message` - Log message

## `client:disconnect`

Triggers when a client disconnect's from the server.

**Params:**
- *String* `id` - ID of a client that disconnected

## `browsers:change`

Triggers when the list of browsers changes i.e. when a client connects to/disconnects from the server.

**Params:**
- *Array* `browsers` - array of `browser`s
- *Object* `browser` - browser family object
- *String* `browser.id` - browser's ID, taken from `browsers` array in `bender.js` configuration file e.g. `Chrome`
- *String* `browser.id` - browser's name, e.g. `chrome`
- *String* `browser.version` - browser's major version, e.g. `35`
- *Array* `browser.clients` - array of clients matching this browser, object in this array are similar to `client:fetch` event's data

## `job:update`

Triggers when a job's changes, i.e. a test from this job finishes.

**Params:**
- *String* `id` - ID of a job