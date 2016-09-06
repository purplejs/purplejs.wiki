This page describes the global javascript API. This API is available without
requiring any modules.

___

### __

This variable is bound to the `ExecutionContext` and is a Java object.
You can access all internal components trough this variable and is used
when integrating existing Java libraries into Javascript.

See [JavaDoc](http://purplejs.io/purplejs/javadoc/latest/) for
`ExecutionContext` documentation.

**Example**

```js
// Get hold of the engine settings
var settings = __.engine.settings;
```
