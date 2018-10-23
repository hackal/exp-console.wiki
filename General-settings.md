## settings/general.vue
If you want to add any general setting only __switches__ are allowed here
1. Append settings array in data () section
```js
import Names from './devtools/settings/names.js' // all settings name feel free to add any here
// some code
data () {
  settings: [
    {
      text: 'Show session events by default', // setting text
      key: Names.show_session_events(), // setting name in setting object
      init: false // initial value
    }
  ]
}
```
2. Everything else is handled by app, that's great!

[Here](https://github.com/hackal/exp-console/wiki/Settings) are described settings as such.