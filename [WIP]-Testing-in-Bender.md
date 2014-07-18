- [Tests project's structure](https://github.com/benderjs/benderjs/wiki/Testing-in-Bender#tests-projects-structure)
- [Test code](https://github.com/benderjs/benderjs/wiki/Testing-in-Bender#test-code)
- [Configuration](https://github.com/benderjs/benderjs/wiki/Testing-in-Bender#configuration)
- [Running a test](https://github.com/benderjs/benderjs/wiki/Testing-in-Bender#running-a-test)

After successfully [installing](https://github.com/benderjs/benderjs/wiki/Installation) Bender, it's time to write a test, configure and run it.

In this example we'll use [Jasmine](http://jasmine.github.io/) framework to write some tests. To run the tests, you'll need [benderjs-jasmine](https://github.com/benderjs/benderjs-jasmine) plugin.

## Tests project's structure

The initial structure of the project looks as follows:
```
.
..
/lib/
    - ago.js
/node_modules/
    - benderjs_jasmine/
/tests/
    - assets/
        - helpers.js
        - results.js
    - script.js
    - html.js
    - html.html
```

- `/lib/ago.js` - tested script
- `/node_modules/` - npm dependencies
- `/tests/` - tests driectory
- `/tests/assets/` - additional scripts used in tests
- `/tests/script.js` - tests for script's basic API
- `/tests/html.js` - tests for script's API modifying HTML
- `/tests/html.html` - HTML template for the above test

## Test code

TODO

## Configuration

TODO

## Running a test

TODO

---

You can download the complete test project from [benderjs-example-project](https://github.com/benderjs/benderjs-example-project) repository.