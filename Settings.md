# Settings

Settings are app's internal configs to make customer journey more enjoyable. They are easily adaptable to be cross-chrome device. But for now they are only stored in browser.

## Logic
To simplify things, there is only __one__* __settings object__ for the whole app. But to remain practical it is recommended that every setting's member is listed in _./devtools/settings/names.js_

*excluding api-end-points

### Flow
1. Settings are firstly requested in root.vue -> created() which returns __promise__
2. The __promise__ is then distributed to all components through props
3.  Settings are then accessed by ``promise.then(resolve)``

Example how to refresh settings
```javascript
import { VueBus } from './helpers/vueBus.js'
import Storage from './helpers/storage.js'
const storage = new Storage()
// some code here

storage.updateSettings(settings, () => { // save settings
	VueBus.$emit('refreshSettings') // reload settings for whole app
})
```

## Add new setting
Every setting section has it's own vue-component.
There are already two setting sections
- [General](https://github.com/hackal/exp-console/wiki/General-settings)
- Api end points setting

These are the steps to make a new setting section:
1. Create a vue-component in _./devtools/settings_
	- Prop named _promise_ is passed with to access current settings
	- Implement method which calls ``this.$emit('saveSettings', settings)`` to save new settings (it will automatically refresh settings upon saving)
2. Register that component in _./devtools/settings<b>.vue</b>_
3. Register component's display name in settings -> created()
```js
this.registerComponentProperties('[name]', '[display_name]')
```
4. See the results for yourself 

The setting now should appear in __settings tab__ in the app