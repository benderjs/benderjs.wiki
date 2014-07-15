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
command argument is required

Usage: bender <command>

command     
  init        Initialize Bender.js for this directory
  clean       Clean all Bender.js local files except the configuration
  server      Start Bender.js server
  version     Print Bender.js version
```

To test your project you will need at least one test framework adapter installed:

```
npm install benderjs-jasmine --save-dev
```

Using `--save-dev` flag will cause npm to add this module to `devDependencies` in project's `package.json` file.