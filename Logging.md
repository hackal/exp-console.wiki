## logger.js
A module which makes logging unified (so it can be easily disabled or viewed)<br>
Usage example:
```js
import Log from './ext/logger.js'
let prefix = 'devtools-root.vue'
let message = 'Hello i am from devtools root.vue, isnt that great?'
let type = 'log' // also: 'error', 'warn'
Log(prefix, message) // we can exclude type bcs its default value is set to 'log'
```
The log above will be displayed in background script console as
```
--------devtools-root.vue---------------
Hello i am from devtools root.vue, isnt that great?
```