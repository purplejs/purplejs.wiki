[PurpleJS](http://purplejs.io) is a simple and capable framework for creating performant web applications without leaving Javascript. It is created in Java to harness the flexibility and performance that Java provides. 

I'll show you how to get started building your first web-application in PurpleJS.

You need to install two things: [Java SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Gradle](https://gradle.org/gradle-download). Java is needed since PurpleJS is built on Java - that does not mean that you will ever need to program in Java, it's only the runtime. Gradle is a build system that is used for building applications in PurpleJS. 

There are multiple ways to create a PurpleJS application, but the fastest is to use PurpleJS Boot. This is a ready-to-go server that's running Jetty and you do not need to worry about anything except your own application logic.


## Setting up the project

To set up the project create a directory to hold the project files - like `myapp`. Go into the directory and create a file called `build.gradle`. This file should contain the following:

```gradle
plugins {
  id "io.purplejs.boot" version "0.8.0"
}
```

To test if this works, start the server by issuing the following command:

```
$ gradle run
```

If everything works, you will see something like this:

```
...
:myapp:classes
:myapp:run
  ____                   _          _ ____
 |  _ \ _   _ _ __ _ __ | | ___    | / ___|
 | |_) | | | | '__| '_ \| |/ _ \_  | \___ \
 |  __/| |_| | |  | |_) | |  __/ |_| |___) |
 |_|    \__,_|_|  | .__/|_|\___|\___/|____/
                  |_|
...
```

Congratulations, the project is now set up and we can start coding our application. Let's leave the application running. The system will pick up any changes so we do not need to restart the server while coding.


## Main application file

If we open our browser and go to [`http://localhost:8080`](http://localhost:8080) we will see an error saying that `/app/main.js` is not found. This is our main entry-point for the application and it is required. 

So, let's create the file `src/main/resources/app/main.js` and add the following:

```js
exports.get = function(req) {
  return {
    body: 'Hello World!'
  };
};
```

When we now refresh our browser again (http://localhost:8080), then a Hello World message appears. Simple, but this illustrates how simple it is to create a controller. You export the HTTP method that should be handled and returns the response. This response has properties like body,  contentType,  headers and status. The status is default set to 200 (OK). If we want to return JSON instead, just set a JSON-array or JSON-object to the body property.

When we now refresh our browser again ([`http://localhost:8080`](http://localhost:8080)), then a `Hello World` message appears. Simple, but this illustrates how simple it is to create a controller. You export the `HTTP method` that should be handled and return the response. This response has properties like `body`, `contentType`, `headers` and `status`. The `status` is default set to `200` (OK). If we want to return JSON instead, just set a JSON-array or JSON-object to the `body` property.

```js
exports.get = function(req) {
  return {
    body: {
      name: 'Bill',
      age: 60
    }
  };
};
```

The above example will output `{ name: 'Bill', age: 60 }` with `status = 200` and `contentType = 'application/json'`.


## Request parameters

Request can contain various information. If you need to see what’s inside the request, just return the entire object as JSON like this:

```js
exports.get = function(req) {
  return {
    body: req
  };
};
```

Let's modify `main.js` to implement a random generator that returns a random number between `1` and `max`. The `max` parameter should be read from `max` request parameter. First, we define the random number function.

```js
function getRandom(max) {
  return Math.floor((Math.random() * max) + 1)
};
```

Then we modify our `exports.get` function to return the random number based on a request parameter.

```js
exports.get = function(req) {
  var max = req.params.max || 10;

  return {
    body: getRandom(max)
  };
};
```

If we now access [`http://localhost:8080`](http://localhost:8080) without any parameters, we will get a random number between 1 and 10. Requesting [`http://localhost:8080?max=100`](http://localhost:8080?max=100) will give a random number between 1 and 100.


## Routing

Sooner or later you will find yourself in need of a router. A router can route requests to different controllers and you can split your logic up into multiple files. Let's change our `main.js` file to include a router.

```js
var router = require('/lib/router')();
```

This router can be configured by adding one or more routes. Every route can match both `HTTP method` and `path`. Let's add a route to get a random number.

```js
router.get('/random', function(req) {
  return {
    body: getRandom(10)
  };
});
```

To make this work we will need to modify our `exports.get` method so it delegates to the router that we have just configured.

```js
exports.get = function(req) {
  return router.dispatch(req);
};
```

If we request [`http://localhost:8080`](http://localhost:8080) again, we will now get a `404` since we no longer have a route on `/`, but on `/random`. Accessing [`http://localhost:8080/random`](http://localhost:8080/random) will now give us a random number between `1` and `10`.

We can also use path parameters to configure a route. If we want to access a random number between `1` and `100` using the `/random/100` we can add a route like this:

```js
router.get('/random/{max}', function(req) {
  return {
    body: getRandom(req.pathParams.max)
  };
});
```

If you now access [`http://localhost:8080/random/100`](http://localhost:8080/random/100) it will give you a random number between `1` and `100`. 

## What's next?

This post is just scratching the surface of what PurpleJS can do. Want to check out what more PurpleJS can do? Please checkout the following resources:

* Main webpage - http://purplejs.io
* Examples - https://github.com/purplejs/purplejs-examples
* GitHub project - https://github.com/purplejs/purplejs
* GitHub wiki - https://github.com/purplejs/purplejs/wiki


