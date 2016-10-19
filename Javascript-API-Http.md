This page describes the `http` Javascript API. The API is bundled in the
`purplejs-http` module. Start using it like this:

```js
var http = require('/lib/http');
```

Available functions:

* [getRequest](#getrequest)
* [isJsonBody](#isjsonbody)
* [bodyAsText](#bodyastext)
* [bodyAsJson](#bodyasjson)
* [bodyAsStream](#bodyasstream)
* [isMultipart](#ismultipart)
* [getMultipartForm](#getmultipartform)
* [getMultipartItem](#getmultipartitem)

___

### getRequest

Returns the current wrapped request. This is a Java object and cannot be
serialized to JSON.

**Example**

```js
var req = http.getRequest();
```
___

### isJsonBody

Returns true if the request-body is json-type. Returns false if the request is
not a body or if it's not of json-type.

**Example**

```js
var flag = http.isJsonBody();
```
___

### bodyAsText

Returns the body as a text string, or undefined if not multipart.

**Example**

```js
var text = http.bodyAsText();
```
___

### bodyAsJson

Returns the body as a json object, or undefined if not multipart or
not of json-type.

**Example**

```js
var json = http.bodyAsJson();
```
___

### bodyAsStream

Returns the body as a binary stream, or undefined if not a body.

**Example**

```js
var stream = http.bodyAsStream();
```
___

### isMultipart

Returns true if the request-body is a multipart form.

**Example**

```js
var multipart = http.isMultipart();
```
___

### getMultipartForm

Returns multipart form if the content-type is multipart.

**Example**

```js
var form = http.getMultipartForm();
```
___

### getMultipartItem

Returns multipart item for name and optional index.

**Arguments**

* `name` {string} - Name of item.
* `index` {number?} - Optional index number. 0 is default.

**Example**

```js
var item = http.getMultipartItem('upload', 0);
```
