- [Overview](https://github.com/benderjs/benderjs/wiki/Framework-adapters#overview)
- [Startup](https://github.com/benderjs/benderjs/wiki/Framework-adapters#startup)
- [Regression handling](https://github.com/benderjs/benderjs/wiki/Framework-adapters#regression-handling)
- [Single test execution](https://github.com/benderjs/benderjs/wiki/Framework-adapters#single-test-execution)
- [API to expose](https://github.com/benderjs/benderjs/wiki/Framework-adapters#api-to-expose)
- [Useful API](https://github.com/benderjs/benderjs/wiki/Framework-adapters#useful-api)

## Overview

A framework adapter is a plugin that wraps and configures a testing framework runner in order to make it work and communicate with Bender.js.

## Startup

**Important!** Test execution shouldn't start before `bender.start` function is called.

This is necessary to make sure the initialization is complete before starting the tests.

## Regression handling

Bender allows to define regressing tests in the configuration file. Check [Configuration - tests](https://github.com/benderjs/benderjs/wiki/Configuration#tests) section for more details on that topic.

Framework adapter should check if the current test meets regression condition and if so, it should mark the current test as *ignored* and proceed.

## Single test execution

Framework adapter should allow to execute a single test from the test file. The conditions to run a single test are following:

- a regression condition is not met
- a `window.location.hash.substr(1)` value is equal to the test's name

The remaining tests should not execute at all or at least should be marked as *ignored*.

## API to expose

Test framework adapter should add two function to `bender` namespace: `start` and `stopRunner`.

### `bender.start()`

TODO

### `bender.stopRunner()`

TODO

## Useful API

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

### `bender.addListener( target, event, handler )`

TODO

### `bender.removeListener( target, event, handler )`

TODO

### `bender.regressions`

TODO

### `bender.testData`

TODO