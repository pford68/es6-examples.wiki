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

## References
* [Gulp, Browserify, and es2015 (SitePoint)](https://www.sitepoint.com/setting-up-es6-project-using-babel-browserify/)
