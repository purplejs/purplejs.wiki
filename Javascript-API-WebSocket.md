This page describes the `websocket` Javascript API. The API is bundled in
the `purplejs-http` module. Start using it like this:

```js
// Import websocket functions
var websocket = require('/lib/websocket');
```

Available functions:

* [send](#send)
* [sendToGroup](#sendtogroup)

___

### send

Send a message to the specified session id. The message can either
be a string or a stream.

**Arguments**

* `id` {string} - Session id to send the message to.
* `message` {any} - Text (or stream) message to send.

**Example**

```js
websocket.send(id, 'Hello World!');
```
___

### sendToGroup

Send a message to the specified session group. The message can either be
a string or a stream. It can also have an optional excludeId to exclude a
specific session id.

**Arguments**

* `group` {string} - Session group to send the message to.
* `message` {any} - Text (or stream) message to send.
* `excludeId` {string?} - Session id to exclude from message sending.

**Example**

```js
// Send to all in group
websocket.sendToGroup('chat', 'Hello World!');

// Send to all, except one session
websocket.sendToGroup('chat', 'Hello World!', id);
```
