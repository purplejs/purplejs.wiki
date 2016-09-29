This library enable the use of [Thymeleaf](http://www.thymeleaf.org/) as a templating language. To start using the library, update your build to include the following dependency:

```
dependencies {
  compile "io.purplejs:thymeleaf:${purplejs.version}"
}
```

### Using

This library only consist of one method called `render`. It takes two parameters: the view and the model. The model is supposed to be a javascript object. Here's an example that renders a list of fruits:

```js
// Require the library.
var thymeleaf = require('/lib/thymeleaf');

// Resolve the view (relative to this script).
var view = resolve('./test.html');

// Create the model.
var model = {
  fruits: [{
    name: 'Apple',
    color: 'Red'
  }, {
    name: 'Pear',
    color: 'Green'
  }]
};

// Render the view with supplied model.
var result = thymeleaf.render(view, model);
```

Here's the Thymeleaf template:

```html
<div>
  <div data-th-each="fruit : ${fruits}">
    Name:
    <div data-th-text="${fruit.name}">Name</div>
    Color:
    <div data-th-text="${fruit.color}">Color</div>
  </div>
</div>
```

### Extending Thymeleaf

To extend Thymeleaf with other dialects, you can create the dialect as normal (refer to the Thymeleaf documentation) and register it using normal Java `ServiceLoader` discovery. Just add a file called `META-INF/services/org.thymeleaf.dialect.IDialect` in your project and add a line for each dialect (qualified class name) you want to register.
 