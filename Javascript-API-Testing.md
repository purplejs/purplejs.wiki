This page describes the `testing` javascript API. The API is bundled in the `purplejs-testing` module. Start using it like this:

```js
var t = require('/lib/testing');
```

Available functions:

* [test](#test-name-func)
* [before](#before-func)
* [after](#after-func)
* [mock](#mock-path-object)
* [assert](#assert-value-message)
* [assertEquals](#assertequals-expected-actual-message)
* [assertNotEquals](#assertnotequals-expected-actual-message)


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

### mock (*path, object*)

Mock a library for require. 

> Arguments:
> * `path` {string} - Full path of the library to mock.
> * `object` {any} - Actual object to return for require.

```js
t.mock('/lib/something', {
  ...
});
```

### assert (*value, [message]*)

Checks if the provided value (`value`) is `true`. Throws an exception if the value is `false`.

> Arguments:
> * `value` {boolean} - Value to be checked for.
> * `message` {string?} - Optional message.

```js
t.assert(1 == value, 'value should be 1');
```

### assertEquals (*expected, actual, [message]*)

Checks if `actual` value is equals to `expected` value (`actual == expected`). Throws exception otherwise.

> Arguments:
> * `expected` {any} - Expected value.
> * `actual` {any} - Actual value.
> * `message` {string?} - Optional message.

```js
t.assertEquals(1, value, 'value should be 1');
```

### assertNotEquals (*expected, actual, [message]*)

Checks if `actual` value is not-equal to `expected` value (`actual != expected`). Throws exception otherwise.

> Arguments:
> * `expected` {any} - Expected value.
> * `actual` {any} - Actual value.
> * `message` {string?} - Optional message.

```js
t.assertNotEquals(2, value, 'value should not be 2');
```
