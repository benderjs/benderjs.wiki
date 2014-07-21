- [Overview](https://github.com/benderjs/benderjs/wiki/Framework-adapters#overview)
- [Startup](https://github.com/benderjs/benderjs/wiki/Framework-adapters#startup)
- [Regression handling](https://github.com/benderjs/benderjs/wiki/Framework-adapters#regression-handling)
- [Single test execution](https://github.com/benderjs/benderjs/wiki/Framework-adapters#single-test-execution)
- [API to expose](https://github.com/benderjs/benderjs/wiki/Framework-adapters#api-to-expose)
- [API to call](https://github.com/benderjs/benderjs/wiki/Framework-adapters#api-to-call)
- [Other useful APIs](https://github.com/benderjs/benderjs/wiki/Framework-adapters#other-useful-apis)

## Overview

A framework adapter is a plugin that wraps and configures a testing framework's runner in order to make it work and communicate with Bender.js.

## Startup

**Important!**

Test execution shouldn't start before `bender.start` function is called.
This is necessary to make sure the initialization is completed before starting a test.

## Regression handling

Bender allows to define regressing tests in the configuration file. Check [Configuration - tests](https://github.com/benderjs/benderjs/wiki/Configuration#tests) section for more details on that topic.

Framework adapter should check if the current test meets regression condition by evaluating the code taken from the `regressions` list. If the condition's result is *truthy*, it should mark the current test as *ignored* and proceed to the next one.

## Single test execution

Framework adapter should allow to execute a single test from the test file. The conditions to run a single test are following:

- a regression condition is not met
- a `window.location.hash` value is equal to the test's name

    Example:
    ```javascript
    if (decodeURIComponent( window.location.hash.substr( 1 ) ) === test.name) {
        // ignore this test
    }
    ```

The remaining tests should not execute at all or at least should be marked as *ignored*.

## API to expose

Test framework adapter should add two function to `bender` namespace: `start` and `stopRunner`.

### `bender.start()`

`bender.start` function will be executed by Bender after the initialization of the test context is completed. This function should start test runner.

### `bender.stopRunner()`

`bender.stopRunner` function will be executed in case some error occurred and the test execution process should be stopped.

## API to call

### `bender.result( result )`

**Params**:
- *Object* `result` - result object
- *String* `result.name` - name of a test / spec
- *Boolean* `result.success` - test result success status, should remain `true` for ignored tests
- *Boolean* `result.ignored` - test ignore status
- *String* `result.module` - name of a suite / module *(optional)*
- *String* `result.fullName` - full name of a test, including e.g. suite *(optional)*

Function should be executed to notify Bender that a single test is complete.

### `bedner.next( result )`

**Params**:
- *Object* `result` - result object
- *Number* `result.duration` - test duration in milliseconds
- *Number* `result.passed` - number of tests passed
- *Number* `result.failed` - number of tests failed
- *Number* `result.ignored` - number of tests ignored
- *Number* `result.total` - total number of tests

Function should be executed to notify Bender that the whole test file is complete.

## Other useful APIs

### `bender.addListener( target, type, handler )`

**Params**:
- *Element* `target` - target element receiving an event
- *String* `type` - type of an event we want to listen for
- *Function* `handler` - function executed when the event occurs

Adds an event listener to a specified target, works with IE8.

### `bender.removeListener( target, type, handler )`

**Params**:
- *Element* `target` - target element receiving an event
- *String* `type` - type of an event we want to remove a listener for
- *Function* `handler` - a listener we want to remove

Removes an event listener from a specified target, works with IE8.

### `bender.regressions`

An object containing a list of regressions in current test's group, where:

- `keys` are IDs of the tests in `<test_file_id>#<test_name>` form
- `values` are regression conditions, a JavaScript code to be evaluated in the test context

### `bender.testData`

An object containing useful test information, such as:
- *String* `id` - ID of the test
- *String* `group` - name of the test's group
- *String* `html` - path to the test's html template
- *String* `js` - path to the test's code
- *Array* `tags` - list of the test's tags

This object can be extended with additional properties by the [plugins](https://github.com/benderjs/benderjs/wiki/Plugins).
