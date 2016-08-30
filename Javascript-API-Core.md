This page describes the `core` javascript API. The API is bundled in `purplejs-core` jar-file and is available by default. Start using it like this:

```javascript
var core = require('/lib/core');
```

Available functions:

* [readText](#readText)
* [readLines](#readLines)
* [processLines](#processLines)
* [getStreamSize](#getStreamSize)
* [newStream](#newStream)
* [loadResource](#loadResource)

### readText

Reads text from a binary stream. If it's not a binary stream it will return a empty string. 

```javascript
var text = core.readText(stream);
```

### readLines

Reads lines from a stream. If it's not a binary stream it will return a empty array. 

```javascript
var lines = core.readLines(stream);
```

### processLines

### getStreamSize

### newStream

### loadResource
