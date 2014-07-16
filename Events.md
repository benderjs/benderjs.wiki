## `dashboard:register`

Triggers when a dashboard connects to Bender's server.

**Params:** 
- *String* `socketId` - ID of the dashboard's socket i.e. `MYz2wlBEHH46vKJYAAAC`

## `dashboard:disconnect`

Triggers when a dashboard connects from Bender's server.

**Params:** 
- *String* `socketId` - ID of the dashboard's socket i.e. `MYz2wlBEHH46vKJYAAAC`

## `client:register`

Triggers when a client(a browser) connects to Bender server.

**Params:**
- *Object* `client` - client details
- *String* `client.id` - ID of the client i.e. `82b3810b-d80e-49bb-834e-354aab53b33a`
- *String* `client.ua` - client's User Agent i.e. `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36`
- *String* `client.addr` - client's address i.e. `192.168.1.5:1030`

## `client:change`

Triggers when a property `ready` of a client(a browser) changes.

**Params:**
- *Object* `client` - client details
- *String* `client.id` - ID of the client i.e. `82b3810b-d80e-49bb-834e-354aab53b33a`
- *String* `client.ua` - client's User Agent i.e. `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36`
- *String* `client.addr` - client's address i.e. `192.168.1.5:1030`
- *String* `client.browser` - name of the client's browser i.e. `chrome`
- *String* `client.version` - major version of the client's browser i.e. `35`
- *Boolean* `client.ready` - client's ready state

## `client:result`

TODO

## `client:fetch`

TODO

## `client:complete`

TODO

## `client:error`

TODO

## `client:log`

TODO

## `client:disconnect`

TODO

## `browsers:change`

TODO

## `job:update`

TODO