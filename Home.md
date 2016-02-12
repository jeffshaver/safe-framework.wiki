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

* Run this:
```bash
gulp watch
```

# Building safe-framework
```bash
npm run build
```

# Building safe-framework examples
```bash
npm run build-examples
```

# Configure Cloud9 to use VIM
```bash
git config --global core.editor vim
```