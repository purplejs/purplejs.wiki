This page describes the `router` Javascript API. The API is bundled in
the `purplejs-router` module. Start using it like this:

```js
// Constructs a new router
var router = require('/lib/router')();
```

Available functions:

* [get](#get)
* [post](#post)
* [delete](#delete)
* [put](#put)
* [head](#head)
* [all](#all)
* [route](#route)
* [filter](#filter)
* [dispatch](#dispatch)

___

### get

Adds a route that matches the GET method.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.get('/persons/{id}', function(req) {
  ...
});
```
___

### post

Adds a route that matches the POST method.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.post('/persons/{id}', function(req) {
  ...
});
```
___

### delete

Adds a route that matches the DELETE method.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.delete('/persons', function(req) {
  ...
});
```
___

### put

Adds a route that matches the PUT method.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.put('/persons', function(req) {
  ...
});
```
___

### head

Adds a route that matches the HEAD method.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.head('/persons/{id}', function(req) {
  ...
});
```
___

### all

Adds a route that matches all methods.

**Arguments**

* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.all('/persons', function(req) {
  ...
});
```
___

### route

Adds a route to this router.

**Arguments**

* `method` {string} - Method to match. `*` for all.
* `pattern` {string} - Path pattern to match.
* `handler` {function} - Handler to execute on match.

**Example**

```js
router.route('POST', '/persons', function(req) {
  ...
});
```
___

### filter

Adds a filter to this router.

**Arguments**

* `filter` {function} - Filter handler to execute.

**Example**

```js
router.filter(function(req, next) {
  ...
});
```
___

### dispatch

Dispatch the request to this router.

**Arguments**

* `req` {object} - Actual request.

**Example**

```js
exports.service = function(req) {
  return router.dispatch(req);
};
```
