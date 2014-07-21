## Overview

Reporters are [plugins](https://github.com/benderjs/benderjs/wiki/Plugins) used to log Bender's [events](https://github.com/benderjs/benderjs/wiki/Events) triggered during the test execution.

## Structure

There are two ways to define a reporter:

- create a typical Bender plugin and bind to the events using `bender.on()` method, see [listening to events](https://github.com/benderjs/benderjs/wiki/Plugins#listening-to-events) section for more details,
- define event callbacks as properties of the reporter:

    Example:
    ```javascript
    module.exports = {
        name: 'bender-reporter-example:',

        'client:complete': function (data) {
            // report test completion
        },

        'client:result': function (data) {
            // report test result
        }
    };
    ```