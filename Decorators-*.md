## Contents
* [What are they?](#what-are-they)
* [Syntax](#syntax)
* [Why Use Decorators?](#why-use-decorators)
* [Transpiling](#transpiling)
* [Linting](#linting)
* [Example](#example)
* [Notes](#notes)
* [References](#references)

## What are they?
They function like decorators in Python.  They have essentially the same syntax as Java annotations, but their function is more about AOP.[1](#es2018)  Decorators are actually nothing more than functions that return another function, and that are called with the appropriate details of the item being decorated. These decorator functions are evaluated once when the program first runs, and the decorated code is replaced with the return value.

* They are functions that return other functions, wrapping the annotated (decorated) function.
* They are applied like Python decorators or Java annotations.

### Currently only supported for classes and class members
The only types of decorator that are currently supported are on classes and members of classes. This includes properties, methods, getters, and setters.


## Syntax
They are prefixed with an `@` symbol and placed immediately before the code being decorated, again like annotations.[2](#draft)  The decorator is followed **optionally** by parentheses, which is a parameter list sent to the decorator.

### Example
```javascript
@log()
@immutable()
class Example {
  @time('demo')
  doSomething() {
    //
  }
}
```

* You can use as many decorators on the same piece of code as you desire.
* Decorators will be applied in the order that you declare them.
* The parentheses are optional.


## Why Use Decorators?
While functional composition is already possible in JavaScript (wrapper functions), it’s significantly more difficult — or even impossible — to apply the same techniques to other pieces of code (e.g. classes and class properties).

The decorator proposal adds support for class and property decorators that can be used to resolve these issues, and future JavaScript versions will probably add decorator support for other troublesome areas of code.

Decorators also allow for a cleaner syntax for applying these wrappers around your code, resulting in something that detracts less from the actual intention of what you’re writing.


## Linting
JSHint doesn't seem to support decorators yet, and they only way to suppress the linting errors about `@` seems to be to ignore the line.  


## Transpiling
I used the following:
```
  "devDependencies": {
    "@babel/core": "^7.0.0-beta.54",
    "@babel/plugin-proposal-decorators": "^7.0.0-beta.54",
    "@babel/preset-env": "^7.0.0-beta.54",
    "babelify": "^9.0.0",
    "browserify": "^16.2.2",
    ...
    "watchify": "^3.11.0"
  }
```

### `.babelrc` file
```
{
  "presets": ["@babel/preset-env"],
  "plugins": [
    ["@babel/plugin-proposal-decorators", { "legacy": true }]
  ]
}
```
* Note that browserify stalled until I added `{"legacy": true}` to `@babel/plugin-proposal-decorators`, as mentioned [here](https://babeljs.io/docs/en/next/babel-plugin-proposal-decorators.html#legacy).

## Example
### decorators.js
```javascript
/**
 *  Decorators for use in the examples
 */
'use strict';

function log(target, name, descriptor) {
    const original = descriptor.value;
    if (typeof original === 'function') {
        descriptor.value = function(...args) {
            console.log(`Arguments: ${args}`);
            try {
                const result = original.apply(this, args);
                console.log(`Result: ${result}`);
                return result;
            } catch (e) {
                console.log(`Error: ${e}`);
                throw e;
            }
        };
    }
    return descriptor;
}

export { log };
```

### decorator-test.js
Importing and using the `log` decorator above:
```javascript
import { log } from './decorators'

class Example {
    @log
    sum(a, b) {
        return a + b;
    }
}

const e = new Example();
e.sum(11, 5);
// Arguments: 11,5
// Result: 16
```



## Notes
1. <a name="es2018"></a>This is not an es2015 feature.  It is planned for a future ECMAScript release.
1. <a name="draft"></a>Note: at the time of writing, the decorators are currently in “Stage 2 Draft” form, meaning that they are mostly finished but still subject to changes.


## References
* https://www.sitepoint.com/javascript-decorators-what-they-are/
* https://babeljs.io/docs/en/next/babel-plugin-proposal-decorators.html#legacy