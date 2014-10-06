Bender runs on [Node.js](http://nodejs.org) and is available as an [NPM](http://npmjs.org) package - `benderjs`.

You can install Bender globally:

```
[sudo] npm install -g benderjs
```

Or locally in your project's directory:

```
npm install benderjs --save-dev
```

After installing Bender globally, `bender` command will be available.

In case of local installation, to run Bender type:

```
./node_modules/benderjs/.bin/bender
```

You should see following message:

```
Error: Missing command for "bender".

Usage: bender <command> [options]

Commands:

  clean    Clean all Bender.js local files except the configuration
  init     Initialize Bender.js for this directory
  run      Run the tests in a browser and output the results to the console
  server   Handle Bender.js server
  version  Print Bender.js version

Options:

  -c, --config    Alternative path to Bender.js configuration file [bender.js]
  -d, --debug     Enable debug logs
  -H, --hostname  Hostname used to run the server
  -p, --port      Port on which the server will listen
```

To test your project you will need at least one test framework adapter installed:

```
npm install benderjs-jasmine --save-dev
```

Using `--save-dev` flag will cause npm to add this module to `devDependencies` in project's `package.json` file.