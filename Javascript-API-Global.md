This page describes the global javascript API. This API is available without
requiring any modules.

Available objects and functions:

* [require](#require)
* [resolve](#resolve)
* [log](#log)
* [__ (double underscore)](#__-double-underscore)

___

### require

Loads a new Javascript (or json) file and returns all exports from that file.
Follows the same parts of the `require-js` specification.

**Arguments**

* `path` {string} - Path for file (relative or absolute).

**Example**

```js
// Require relative javascript file
var other = require('./other.js');

// Require absolute javascript file
other = require('/path/to/other.js');

// Require without .js extension
other = require('./other');
```

___

### resolve

Resolves a path to another file and returns a reference to this file. Can
use relative or absolute path.

**Arguments**

* `path` {string} - Path to resolve (relative or absolute).

**Example**

```js
// Resolve relative to this
var path = resolve('./other.html');
```

___

### log

This object has four logging functions (`debug`, `info`, `warning`, `error`). Each
takes the same number of arguments and will log to the specified logging
channel.

**Arguments**

* `message` {string} - Message that can be formatted using sprintf syntax.
* `args` {any...} - An optional list of arguments to be used in the format string.

**Example**

```js
// Log debug message
log.debug('Logging debug');

// Log info message
log.info('Logged as %s', 'info');

// Log warning message
log.warning('This is %s as %s', 'logged', 'warning');

// Log error message
log.error('This is an error message');
```

___

### __ (double underscore)

This variable is bound to the `ExecutionContext` and is a Java object.
You can access all internal components through this variable. It is used
when integrating existing Java libraries into Javascript.

See [JavaDoc](http://purplejs.io/purplejs/javadoc/latest/) for
`ExecutionContext` documentation.

**Example**

```js
// Get ahold of the engine settings
var settings = __.engine.settings;
```
