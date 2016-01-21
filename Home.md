# Hot Module Reloading and Cloud 9

* Follow the steps on [cloud nine](https://docs.c9.io/docs/multiple-ports) to enable the port 8081
* Change the gulpfile.js file like this:
```javascript
// Change the following line
b.plugin(liveReactLoad)
// to this
b.plugin(liveReactLoad, {port: 8081, host: 'safe-framework-<username>.c9users.io'})
```
* Run `gulp watch`