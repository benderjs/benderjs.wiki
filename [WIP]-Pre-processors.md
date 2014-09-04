- [Overview](https://github.com/benderjs/benderjs/wiki/Pre-processors#overview)
- [Structure](https://github.com/benderjs/benderjs/wiki/Pre-processors#structure)
- [File object](https://github.com/benderjs/benderjs/wiki/Pre-processors#file-object)

## Overview

Pre-processors are [plugins](https://github.com/benderjs/benderjs/wiki/Plugins) used to process a file's content when it's read for the first time. These can be used to alter a file's content e.g. by instrumenting the code like code coverage tools do or compile a CoffeScript code to JavaScript.

## Structure

A typical pre-processor should expose a `process` function. For more advanced builders you can use attach and init API - check [Structure of a plugin](https://github.com/benderjs/benderjs/wiki/Plugins#structure-of-a-plugin) section for more details.

## File object