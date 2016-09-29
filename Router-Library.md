This library implements a simple HTTP router. When using PurpleJS Boot, it will automatically be added to your project as a transitive dependency. But it not, update your build to include the following dependency:

```
dependencies {
  compile "io.purplejs:purplejs-router:${purplejs.version}"
}
```

See a complete example on how to use the routes here: https://github.com/purplejs/purplejs-examples/tree/master/restful.

### Using

The first thing you will need to to is to create a router object in your controller. You can create multiple routers if you want to, but here we will illustrate the use of one single router.

```js
// Create a new router.
var router = require('/lib/router')();
```

Next thing to do is to dispatch all requests to the newly created router. 

```js
// Dispatch all requests to the router.
exports.service = function(req) {
  return router.dispatch(req);
};
```

### Adding routes

You can add routes that matches a method and a path. The path can also have placeholders (or path-parameters) as shown later. Let's add some routes:

```js
// Add a route for GET method.
router.get('/persons', function(req) {
  ...
});

// Add a route for POST method.
router.post('/persons', function(req) {
  ...
});
```

To add routes with path-parameters, use `{..}` notation:

```js
// Add a router for person.
router.get('/persons/{id}', function(req) {
   
  // Get the path parameter named "id".
  var id = req.pathParams.id;
  ...

});
```

Or, if you want to restrict it to a regular expression:

```js
router.get('/persons/{id:[0-9]+}', function(req) {
  ...
});
```

To allow for matching all that starts with a path, you can use regular expressions for this too:

```js
router.get('/match/everything/{path:.+}', function(req) {
  ...
});

You can also match for every HTTP methods:

```js
router.all('/persons', function(req) {
  ...
});
```

And to match for a generic method and path:

```js
router.route('PATCH', '/persons', function(req) {
  ...
});
```

### Filters

Filters can be added to the routing. All filters are executed in the order that it was added. In each filter you can decide if you want to go to the next in chain or just abort the execution chain. 

```js
// Add a filter to just log the request.
router.filter(function(req, next) {

  // Log info.
  log.info('Entered ' + req.path);

  // Execute next and return.
  return next(req);

});
```
