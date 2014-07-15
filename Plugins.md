Bender [server](https://github.com/benderjs/benderjs/wiki/Server) part is based on [broadway](https://github.com/flatiron/broadway) that introduces [Inversion of control](http://en.wikipedia.org/wiki/Inversion_of_control) to increase modularity, allow easy application extensibility and better composition.

Using broadway's API, you can create custom plugins that have full access to application`s core and modules.

## Plugin types

There are four basic types of plugins defined:

- [framework](https://github.com/benderjs/benderjs/wiki/Framework adapters) - adapter for a test framework
- [reporter](https://github.com/benderjs/benderjs/wiki/Reporters) - server log reporter
- [testbuilder](https://github.com/benderjs/benderjs/wiki/Test builders) - test builder
- [pagebuilder](https://github.com/benderjs/benderjs/wiki/Page builders) - test page builder

However, you can create a plugin that does not fit to any of the above groups.
You can also create a plugin that combines 2 or more of the above, [benderjs-jquery](https://gihub.com/benderjs/benderjs-jquery) plugin is a good example of that approach - it consists of a `pagebuilder` and a `testbuilder`.

## Naming convention

All Bender plugins should be named according to following convention:

```
bender-<plugin type>-<plugin name>
```

Exceptionally, for plugins that don't fit in any of the above types, you can skip plugin's type and name it in following way:

```
bender-<plugin name>
```

## Plugin structure

Bender plugins are distributed as [NPM](http://npmjs.org) packages. This means, it should consist of at least three files:

- index.js
- package.json
- README.md

*TODO - index.js file structure*

## Custom plugin configuration

If the plugin requires some additional configuration from a user, it can access to Bender's configuration and options defined in `bender.js` file.

Example:

In `bender.js` configuration file:
```javascript
{
    applications: {...},
    
    customOption: 'foo',

    tests: {...}
}
```
In the plugin's code:

```javascript
module.exports = {
    name: 'benderjs-customPlugin',
    
    attach: function () {
        var bender = this;
        console.log(bender.conf.customOption); // 'foo'
    },
    
    init: function () {
        var bender = this;
        console.log(bender.conf.customOption); // 'foo'
    }

};

```


Please note that some of the configuration options names are reserved for Bender core, so in case you really need to use them, please avoid modifying them.

## Dependency check

Some of the plugins may depend on others. To make sure all of the dependencies are available, use `bender.checkDeps` API.

```
checkDeps(<current_plugins_name>, <dependency_1_name>, <dependency_2_name> ...)
```

Example:
```javascript
module.exports = {
    name: 'benderjs-customPlugin',
    
    attach: function () {
        var bender = this;

        bender.checkDeps('customPlugin', 'benderjs-jquery', 'benderjs-otherCustomPlugin');
        
        bender.otherCustomPlugin.method();
    }
};
```

If one or more dependencies are missing, following message will appear in the console and Bender will be stopped:

```
error: Missing module: <dependency_name>
error: Module <plugin_name> requires: <list_of_dependencies>
```