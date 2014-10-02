- [Overview](https://github.com/benderjs/benderjs/wiki/Template-files#overview)
- [Usage](https://github.com/benderjs/benderjs/wiki/Template-files#usage)
- [How it works](https://github.com/benderjs/benderjs/wiki/Template-files#how-it-works)

## Overview

Bender allows using template files in your tests. You can use them to provide some common scripts or HTML for tests.

## Usage

There are two kinds of templates you can use:
- **\_\_template\_\_.js** file - to provide a common JavaScript
- **\_\_template\_\_.html** file - to provide an HTML template

## How it works

While building the tests, [test builders](https://github.com/benderjs/benderjs/wiki/Test-builders) scan all test directories specified in the configuration looking for files. When a test is built a builder seeks for it's HTML and JavaScript or Markdown file (for manual tests).

If there's no HTML with the same name as the .js/.md file, Bender will seek for a **\_\_template\_\_.html** file in the same directory level.

Also, if Bender founds **\_\_template\_\_.js** file in the same directory level, it will be used along with the .js/.md file.