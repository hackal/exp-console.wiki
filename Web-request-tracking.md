## webRequest.js
Class to simplify tracking __web-requests__. By default we don't block to avoid bad user experience. But they can be blocked. Read here [web-request documenation](https://developer.chrome.com/extensions/webRequest).<br>Usage:
```js
import Request from './helpers/webRequest.js'
const googleRequests = new Request(['*://*.google.com']) // all requests to 'google.com'
googleRequests.beforeRequest(request => {
	console.log('before')
})
googleRequests.complete((request, headers) => {
	console.log(headers)
})
googleRequests.error(error => {
	console.log('error')
})
// lifecycle: 'before' -> if error -> 'error' else -> headers
googleRequests.updateFilters(['*://*.google.com', '*://*.youtube.com']) // overrides to all requests to google and youtube
```