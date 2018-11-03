# Most possible failures
Here is the step by step tutorial (requires debugging skills), what to do if the extension broke
## The events aren't tracking properly
1. Check if you have the current domain in our api-settings by printing the storage in console
2. Check if we track any web-request (_background.js_) [documentation](https://github.com/hackal/exp-console/wiki/Web-request-tracking)
3. Check if the extension communications between scripts is correct [documentation](https://github.com/hackal/exp-console/wiki/Bus-&-Communication)
4. Check if front-end is parsing the web-request correctly [documentation](https://github.com/hackal/exp-console/wiki/Filters-&-request-parsing)
5. Check if the parsed request is passed properly through props. To be exact, the communication between root.vue <-> events.vue
6. I have a bad news for you. The error you stumble-upon is not common. Now it only depends on your debugging skills. But we __believe__ in you. You are a __hero__ this extension needs ❤

## General debugging tip
One tip that you probably already know but it sure helped me many times. Is to make a new __git-branch__ and change the code there. All changes will be easily reverted. And you won't be scared to experiment. Good luck!