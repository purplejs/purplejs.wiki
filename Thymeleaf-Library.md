This library enable the use of [Thymeleaf](http://www.thymeleaf.org/) as a templating language. To start using the library, update your build to include the following dependency:

```
dependencies {
  compile "io.purplejs:thymeleaf:${purplejs.version}"
}
```

### Extending Thymeleaf

To extend Thymeleaf with other dialects, you can create the dialect as normal (refer to the Thymeleaf documentation) and register it using normal Java `ServiceLoader` discovery. Just add a file called `META-INF/services/org.thymeleaf.dialect.IDialect` in your project and add a line for each dialect (qualified class name) you want to register.
 