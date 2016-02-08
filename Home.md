# Setting up Cloud 9

## Updating Node/NPM
We should keep our install of nodejs up-to-date. As of this writing, the latest version if `v5.5.0`.

```bash
nvm install v5.5.0
nvm alias default v5.5.0
```

## Install node modules
```bash
# From the base directory
npm install
# Change to the examples directory
cd examples
npm install
```

## Install Gulp
```bash
npm install -g gulp
```

## Create a config file
```
// config.js
module.exports = {
  hotModuleReloadUri: 'safe-framework-<username>.c9users.io',
  port: process.env.PORT
}
```

# Node server changes for Cloud 9
* In server.js change these lines:
```javascript
// Change these
app.listen(5000, function () {
  console.log('Listening on port 5000')
})
// To this:
app.listen(process.env.PORT, function () {
  console.log('Listening on port ' + process.env.PORT)
})
```

# Hot Module Reloading and Cloud 9

* Follow the steps on [cloud nine](https://docs.c9.io/docs/multiple-ports) to enable the port 8081
* Change the gulpfile.js file like this:
```javascript
// Change the following line
b.plugin(liveReactLoad, {})
// To this
b.plugin(liveReactLoad, {port: 8081, host: 'safe-framework-<username>.c9users.io'})
```
* Run `gulp watch`

# Building safe-framework
```bash
npm run build
```

# Building safe-framework examples
```bash
npm run build-examples
```