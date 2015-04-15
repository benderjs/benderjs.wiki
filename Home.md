## What is Bender.js?

Bender.js is a tool for distributed JavaScript testing on multiple browsers.

Currently supported browsers are:
- Desktop
    - Firefox
    - Chrome
    - Opera
    - Safari
    - Internet Explorer 8+
- Mobile
    - ???

It was originally created as the testing platform for [CKSource](http://cksource.com) projects: 

- [CKEditor](http://ckeditor.com)
- [CKFinder](http://ckfinder.com)

It consists of the Server written in [Node.js](http://nodejs.org) and the Dashboard created with [Backbone.js](http://backbonejs.org/), [Marionette.js](http://marionettejs.com/) and [Bootstrap](http://getbootstrap.com/).

It's easy to customize, highly configurable and extensible thanks to [plugins](https://github.com/benderjs/benderjs/wiki/Plugins).

## Available test frameworks

- [benderjs-jasmine](https://github.com/benderjs/benderjs-jasmine) - adapter for [Jasmine](http://jasmine.github.io)
- [benderjs-qunit](https://github.com/benderjs/benderjs-qunit) - adapter for [QUnit](http://qunitjs.com)
- [benderjs-mocha](https://github.com/benderjs/benderjs-mocha) - adapter for [Mocha](http://visionmedia.github.io/mocha/)
- [benderjs-yui](https://github.com/benderjs/benderjs-yui) - adapter for [YUI3](http://yuilibrary.com/yui/docs/test/)

## Available plugins

- [benderjs-chai](https://github.com/benderjs/benderjs-chai) - adapter for [Chai](http://chaijs.com) assertions
- [benderjs-sinon](https://github.com/benderjs/benderjs-sinon) - adapter for [Sinon.js](http://sinonjs.org)
- [benderjs-amd](https://github.com/benderjs/benderjs-amd) - basic AMD support using [Require.js](http://requirejs.org/)
- [benderjs-coverage](https://github.com/benderjs/benderjs-coverage) - code coverage support using [Istanbul](http://gotwarlost.github.io/istanbul/)
- [benderjs-jquery](https://github.com/benderjs/benderjs-jquery) - creates multiple tests for specified jQuery versions
- [benderjs-reporter-junit](https://github.com/benderjs/benderjs-reporter-junit) - JUnit XML compatible reporter
- [benderjs-proxy](https://github.com/benderjs/benderjs-proxy) - HTTP proxy for Bender.js using [node-http-proxy](https://github.com/nodejitsu/node-http-proxy)
- [benderjs-promise](https://github.com/benderjs/benderjs-promise) - ES6-style Promises for Bender.js