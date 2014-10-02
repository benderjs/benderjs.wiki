- [Overview](https://github.com/benderjs/benderjs/wiki/Manual-tests#overview)
- [Structure](https://github.com/benderjs/benderjs/wiki/Manual-tests#structure)
- [Testing](https://github.com/benderjs/benderjs/wiki/Manual-tests#testing)
- [Configuration](https://github.com/benderjs/benderjs/wiki/Manual-tests#configuration)
- [Test directives](https://github.com/benderjs/benderjs/wiki/Manual-tests#test-directives)

## Overview

Bender lets you create and execute manual tests. These can be use in scenarios that couldn't be covered by automatic tests e.g. when some user action is necessary.

## Structure

Every manual test should contain the following files:
- **.md** file containing test scenario
- **.js** file (optional)
- **.html** file (optional)

Additionally, manual tests can utilize [template files](https://github.com/benderjs/benderjs/wiki/Template-files) - **\_\_template\_\_.js** and **\_\_template\_\_.html** - located in the same directory as the **.md** file to execute some common code.

## Testing

A manual test is executed in similar ways as the automatic one, you can:
- run it directly using a test's URL
- run it along with other tests from the dashboard
- run it in a job on a connected client browser accepting manual tests

During manual testing, an additional panel containing a test scenario will be shown on the left.

Depending on the type of a test, it will contain 2 buttons:
- *Pass* and *Fail* for fully manual tests
- *Finish* and *Fail* for mixed tests

While *Pass* and *Fail* button will result in completing the test accordingly, a *Finish* button will execute its automatic part. The result of an automatic part will be treated as a final result of a test.

Additionally, every list item found in a test scenario will contain a small checkbox. This can be use to mark which step(s) of a manual test failed. This information will be included in the results.

## Configuration

You can configure a timeout for manual tests using `manualTestTimeout` option in your `bender.js` configuration file. You can also define which browsers should accept manual tests e.g. while creating a job. For this purpose use `manualBrowsers` option. For more details please check [Configuration](https://github.com/benderjs/benderjs/wiki/Configuration) wiki page.

## Test directives

It is possible to use [test directives](https://github.com/benderjs/benderjs/wiki/Test-directives) in a manual test's .md file. To do this, use `@<directive>: <value>` syntax at the top of the file.

Example:

```
@bender-tags: foo,bar,baz

- manual step one
- manual step two

...
```

Additionally, test directives found in .js and .md files will be merged if possible.