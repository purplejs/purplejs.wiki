This page describes the global javascript API. This API is available without
requiring any modules.

Available objects and functions:

* [require](#require)
* [resolve](#resolve)
* [log.debug](#log)
* [log.info](#log)
* [log.warning](#log)
* [log.error](#log)

___

### require

Loads a new javascript (or json) file and return all exports from that file.
Follows the some parts of the `require-js` specification.

**Arguments**

* `path` {string} - Path for file (relative or absolute).

**Example**

```js
// Resolve relative javascript file
var other = resolve('./other.js');

// Resolve absolute javascript file
other = resolve('/path/to/other.js');

// Resolve without .js extension
other = resolve('./other');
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

### __ (double underscore)

This variable is bound to the `ExecutionContext` and is a Java object.
You can access all internal components trough this variable and is used
when integrating existing Java libraries into Javascript.

See [JavaDoc](http://purplejs.io/purplejs/javadoc/latest/) for
`ExecutionContext` documentation.

**Example**

```js
// Get hold of the engine settings
var settings = __.engine.settings;
```
