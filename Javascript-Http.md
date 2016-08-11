
This library contains http related functionality and is bundled with the system when you are
using the `http` module.

```
var http = require('http');
```

## `textBody()`

Returns the request body as text if applicable. If not, then return `undefined`.

*Returns*
    `{String}` if request body can be converted as text, `undefined` if not.
