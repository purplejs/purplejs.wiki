This page describes the `testing` javascript API. The API is bundled in the `purplejs-testing` module. Start using it like this:

```js
var t = require('/lib/testing');
```

Available functions:

* [test](#test-name-func)
* [before](#before-func)
* [after](#after-func)


### test (*name, func*)

This method adds a named (`name`) test that calls the provided function (`func`).

> Arguments:
> * `name` {string} - Name of the test method to add.
> * `func` {function} - Actual test function.

```js
t.test('should add numbers', function() {
   ...
});
```

### before (*func*)

Sets a method that should be executed before every test. This can be used to setup some fixtures that needs to be reset for each test.

> Arguments:
> * `func` {function} - Function to be called before each test.

```js
t.before(function() {
   ...
});
```

### after (*func*)

Sets a method that should be executed after every test. This can be used to clean up state after test.

> Arguments:
> * `func` {function} - Function to be called after each test.

```js
t.after(function() {
   ...
});
```

### assertTrue (*actual*)

Checks if the provided value (`actual`) is `true`. Throws an exception if the value is `false`.

> Arguments:
> * `actual` {boolean} - Value to be checked for.

```js
t.assertTrue(1 == value);
```
