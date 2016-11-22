## Setup
### NPM Modules
* browserify
* gulp
* babelify
* babel-preset-es2015
* lite-server
* Others:  del, gulp-if, etc. for the usual tasks in task/common.js, tasks/browserify.js, etc.

### ``package.json``
#### ``browserify`` field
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

### Browserify task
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

### Browsersync Configuration
Browsersync, which lite-server uses behind the scenes, is configured in a bs-config.json file.  I point to the location of that file in the "scripts" section of package.json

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
