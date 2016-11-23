## Contents
* [Setup](#setup)
   * [Required NPM Modules](#npm-modules)
   * [Browserify](#browserify)
   * [BrowserSync](#browsersync-configuration)
* [References](#references)

## Setup
### NPM Modules
* browserify
* gulp
* babelify
* babel-preset-es2015
* lite-server
* Other NPM Modules:  del, gulp-if, etc. for the usual tasks in task/common.js, tasks/browserify.js, etc.


### Browserify
In the Browserify Gulp task, I removed my usual folderify transform for support ``config`` on the client side.  There is no transform in the task now.  I configure the transform in package.json.

```javascript

// From the Browserify Gulp task file
/**
 * Tasks related to Browserify
 */

var gulp = require('gulp'),
    browserify = require("browserify"),
    gulpif = require('gulp-if'),
    streamify = require('gulp-streamify'),
    uglify = require('gulp-uglify'),
    rename = require('gulp-rename'),
    source = require('vinyl-source-stream'),
    watchify = require('watchify'),
    sourcemaps = require('gulp-sourcemaps'),
    config = require("config"),
    opts = {
        entries: './main.js',
        basedir: './src/js',
        debug: config.debug,
        cache: {},
        packageCache: {}
    },
    b = browserify(opts);



function bundle(){
    return b.bundle()
        .pipe(source('./src/js/main.js'))
        .pipe(gulpif(config.debug === false, streamify(uglify())))
        .pipe(rename("main.js"))
        //.pipe(sourcemaps.init({loadMaps: true})) // loads map from browserify file
        // Add transformation tasks to the pipeline here.
        //.pipe(sourcemaps.write('./')) // writes .map file
        .pipe(gulp.dest('./build/js'));
}

/*
 Browserify task.

 Fetches dependencies, and compresses the resulting JS bundle if not in debug mode.
 */
gulp.task("browserify", bundle);
b.on('update', bundle);
```

Then I add the following ``browserify`` field to package.json.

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
    ],
    "plugin": [
      "watchify",
      {
        "delay": 100,
        "ignoreWatch": ["**/node_modules/**"],
        "poll": true
      }
    ]
  }
```

### BrowserSync Configuration
BrowserSync, which lite-server uses behind the scenes, is configured in a bs-config.json file.  I point to the location of that file when I start lite-server.

For lite-server, I add a "dev" property to "scripts" in package.json  Then to run the dev server, type ``npm run dev.``  Note that I point to the location of the BrowserSync configuration with the ``-c`` option.  

#### package.json
```json
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "lite-server -c config/bs-config.json"
  },
```

#### bs-config.json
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
