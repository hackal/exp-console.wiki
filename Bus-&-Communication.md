# Bus overview
Bus is a class which simplifies the communication between background script and other scripts.  It's __one way communication__, meaning that you will be able to use it only for __background script__ -> __other scripts__. Now let's dive into setting up the connection. It is based of Vue communication system so it uses ``$on() `` and ``$emit()`` methods. 
<br><br>Before coding, i recommend reading [tabs documentation](https://developer.chrome.com/extensions/tabs). 

## Set-up
### Back-end & Emitting events
Simply import the module and create new instance. Pass to the constructor __true__ to indicate that you are setting it up as a back-end code.
```js
import Bus from '../helpers/bus.js'
const bus = new Bus(true) // pass true to indicate constructor, that you are back-end
```
To trigger an event. Call method __$emit( string eventName, any value, number tabId)__.<br>
Here is example of triggering event _navigate_ and passing the value of a new url, when another page is loading. 
```js
chrome.tabs.onUpdated.addListener((tabId, changeInfo, tab) => {
	if (changeInfo.status  ===  'loading') {
		bus.$emit('navigate', tab.url, tabId)
	}
})
```
### Front-end & Listening to Events
Include the module, make a new instance and connect by tab id. Boom done!
But the __bus__ is already set for whole __developer tools__ so you won't probably need this.
```js
import Bus from '../helpers/bus.js'
const bus = new Bus()
```
Then just call  __\$on( string eventName, callback with value )__ method. <br>If you are in any vue-component, the member __$bus__  is already set-up. <br><br>Example bellow illustrates how to listen to a _navigation_ event.
```js
// vue-component
created () {
	this.$bus.$on('navigate', url => {
		console.log(url)
	})
}
```

### Alternatives
If you would need an alternative to our __bus__  read about [message passing](https://developer.chrome.com/extensions/messaging).<br> One __trick__ which is not really mentioned in the documentation is to use __getBackgroundPage__ method.
```js
chrome.runtime.getBackgroundPage().console.log('Hello i am from front-end : )')
// the msg above will be logged in background script
```