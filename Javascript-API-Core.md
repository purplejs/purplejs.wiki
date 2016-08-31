This page describes the `core` javascript API. The API is bundled in the `purplejs-core` module. Start using it like this:

```js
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

### getStreamSize

### newStream

### loadResource
