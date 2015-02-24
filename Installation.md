Bender runs on [Node.js](http://nodejs.org) and is available as an [NPM](http://npmjs.org) package - `benderjs`.

~~You can install Bender globally:~~

Starting with Bender 0.2.0 you have to use a separate [CLI module](http://github.com/benderjs/benderjs-cli) that registers a global `bender` command and is used to launch local Bender installations.

To install it globally run:
```
npm install benderjs-cli -g
```

Now you can install a local copy of Bender for your project:

```
npm install benderjs --save-dev
```

To test if everything went OK, try running `bender` command. You should see the following message:

```
Usage: bender <command> [options]

Commands:

  clean    Clean all Bender.js local files except the configuration
  init     Initialize Bender.js for this directory
  run      Run the tests in a browser and output the results to the console
  server   Handle Bender.js server

Options:

  -c, --config    Alternative path to Bender.js configuration file [bender.js]
  -d, --debug     Enable debug logs
  -H, --hostname  Hostname used to run the server
  -p, --port      Port on which the server will listen
  -v, --version   Print current Bender.js version
```

To test your project you will need at least one test framework adapter installed:

```
npm install benderjs-jasmine --save-dev
```

Using `--save-dev` flag will cause npm to add this module to `devDependencies` in project's `package.json` file.

Now you should be ready to [configure](https://github.com/benderjs/benderjs/wiki/Configuration) Bender for your project.