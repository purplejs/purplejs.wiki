This page describes the `core` javascript API. The API is bundled in the `purplejs-core` module. Start using it like this:

```js
// Import core functions
var core = require('/lib/core');
```

Available functions:

* [readText](#readtext)
* [readLines](#readlines)
* [processLines](#processlines)
* [getStreamSize](#getstreamsize)
* [newStream](#newstream)
* [loadResource](#loadresource)

___

### readText

Reads text from a binary stream. If it's not a binary stream it will return a empty string.

**Arguments**

* `stream` {stream} - Stream to read text from.

**Example**

```js
var text = core.readText(stream);
```
___

### readLines

Reads lines from a stream. If it's not a binary stream it will return a empty array.

**Arguments**

* `stream` {stream} - Stream to read text lines from.

**Example**

```js
var lines = core.readLines(stream);
```
___

### processLines

Process lines from a stream.

**Arguments**

* `stream` {stream} - Stream to read text lines from.
* `func` {function} - Callback that is called for each line.

**Example**

```js
core.processLines(stream, function(line) {
  ...
});
```
___

### getStreamSize

Returns the size of a stream.

**Arguments**

* `stream` {stream} - Stream to read get size from.

**Example**

```js
var size = core.getStreamSize(stream);
```
___

### newStream

Returns a new stream from a string.

**Arguments**

* `text` {string} - Text to create stream from.

**Example**

```js
var stream = core.newStream('Hello World!');
```
___

### loadResource

Loads a resource from the specified path. Returns a stream if exists or
`undefined` if not.

**Arguments**

* `path` {any} - Path to read from. Can be of a resource or string.

**Example**

```js
// Using a string-based path
var stream1 = core.loadResource('/path/to/resource.txt');

// Using it with resolve
var stream2 = core.loadResource(resolve('../resource.txt'));
```
