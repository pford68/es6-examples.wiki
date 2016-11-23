## Contents
* [Setup](#setup)
   * ES6 Requirements
      * [Required NPM Modules](#required-npm-modules)
      * [package.json additions](#packagejson)
      * [Browserify](#browserify-task)
   * Project Requirements
      * [BrowserSync](#browsersync-configuration)
* [References](#references)

## Setup
### ES6 Requirements
#### Required NPM Modules
* browserify
* gulp
* babelify
* babel-preset-es2015
* lite-server

#### ``package.json``
##### ``scripts`` field
For lite-server, I add a "dev" property to "scripts."  Then to run the dev server, type ``npm run dev.``  Note that I point to the location of the BrowserSync configuration with the ``-c`` option.  More on that below.

```json
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "lite-server -c config/bs-config.json"
  },
```
##### ``browserify`` field
```json
"browserify": {
    "transform": [
      [
        "babelify",
        {
          "presets": [
            "es2015"
          ]
        }
      ]
    ]
  }
```

#### Browserify task
Below I removed my usual folderify transform for support ``config`` on the client side.  There is no transform in the task now.  I configured the transform in package.json.

```javascript

// From the Browserify Gulp task file
/*
 Browserify task.

 Fetches dependencies, and compresses the resulting JS bundle if not in debug mode.
 */
gulp.task("browserify", function(){

    var b = browserify({
        entries: './main.js',
        basedir: './src/js',
        debug: config.debug
    });

    return b.bundle()
        .pipe(source('./src/js/main.js'))
        .pipe(gulpif(config.debug === false, streamify(uglify())))
        .pipe(rename("main.js"))
        .pipe(gulp.dest('./build/js'));
});

```

### Project Requirements
#### Other NPM Modules
del, gulp-if, etc. for the usual tasks in task/common.js, tasks/browserify.js, etc.

#### BrowserSync Configuration
BrowserSync, which lite-server uses behind the scenes, is configured in a bs-config.json file.  I point to the location of that file in the "scripts" section of package.json

##### bs-config.json
```json
{
  "port": 9000,
  "files": ["./src/**/*.{html,htm,css,js}"],
  "server": { "baseDir": "./build" },
  "browser": "google chrome"
}
```

## References
* [Gulp, Browserify, and es2015 (SitePoint)](https://www.sitepoint.com/setting-up-es6-project-using-babel-browserify/)
* [ES6 Features](https://github.com/lukehoban/es6features)
