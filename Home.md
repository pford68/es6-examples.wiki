## Contents
* [Project Setup](#project-setup)
   * [Required NPM Modules](#npm-modules)
   * [Browserify](#browserify)
   * [BrowserSync](#browsersync-configuration)
* [References](#references)

## Project Setup
### NPM Modules
* browserify
* gulp
* babelify
* babel-preset-es2015
* lite-server
* Other NPM Modules:  del, gulp-if, etc. for the usual tasks in task/common.js, tasks/browserify.js, etc.


### Browserify
To convert ES6 to usable JavaScript, use the Babelify transform with Browserify.  You can configure `babelify` in the gulp files or in `.babelrc`.  

#### `.babelrc` example
```json
{
  "presets": ["@babel/preset-env"]
}      
```

* If you configure babel in `.babelrc`, babeilify needs no other configuration in gulp files:[<sup>1</sup>](#babelify)

   ```javascript
   bundler = watchify(browserify(opts), {poll: true})
    .transform('babelify')
    .on('update', bundle)
    .on('error', e => {
        console.log(e.message);
        bundler.emit('end');
    });
   ```


### BrowserSync Configuration
BrowserSync, which lite-server uses behind the scenes, is configured in a bs-config.json file.  I point to the location of that file when I start lite-server.

For lite-server, I add a "dev" property to "scripts" in package.json  Then to run the dev server, type ``npm run dev.``  Note that I point to the location of the BrowserSync configuration with the ``-c`` option.  

#### package.json
```json
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "lite-server -c bs-config.json"
  },
```

#### bs-config.json
```json
{
  "port": 9000,
  "files": ["./build/**/*.{html,htm,css,js}"],
  "server": { "baseDir": "./build" },
  "browser": "google chrome"
}
```

In this bs-config, we have the server serve from the ``build`` directory, and I have BrowserSync watch that directory (not ``src``) for changes.


## Notes
1. <a name="babelify"></a>Configuring babelify without `.babelrc` looks like this,  in a Gulp file:
   ```javascript
   bundler = watchify(browserify(opts), {poll: true})
    .transform('babelify', { presets: ["@babel/preset-env"]})
    .on('update', bundle);
   ```

## References
* [SitePoint Links](https://www.sitepoint.com/?s=ecmascript+6)
* [Gulp, Browserify, and es2015 (SitePoint)](https://www.sitepoint.com/setting-up-es6-project-using-babel-browserify/)
* https://gist.github.com/danharper/3ca2273125f500429945 (Example of Gulp with Browserify and Babel)
* [ES6 Features](https://github.com/lukehoban/es6features)
* https://www.sitepoint.com/shorthand-javascript-techniques/
