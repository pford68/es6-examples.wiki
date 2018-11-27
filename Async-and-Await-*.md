## Contents
* [Summary](#summary)
* [Description](#description)
* [Syntax](#syntax)
* [Benefits](#benefits)
   * [Caveats](#caveats)
* [Error Handling](#error-handling)
* [Transpiling](#transpiling)
* [Notes](#notes)
* [References](#references)
* [Related](#related)

## Summary
* `async` is used to **declare** an asynchronous function.
* `await` is used when you **invoke** an asynchronous function.  
  * But it can only be used within another asynchronous function.
* The `aysnc/await` syntax looks like synchronous code, thus is easier to read.  But behind the scenes it works just like Promises.  
  * So code marked `await` inside the `async` function will wait for Promise resolution, and the execution inside the function will pause.
  * But code outside the `async` function will proceed.
* For asynchronous functions that want to run in parallel, use `Promise.all()` insstead.


## Description
Promises can be daunting, so ES2017 introduced async and await. While it may only be syntactical sugar, it makes Promises far sweeter, and you can avoid `.then()` chains altogether.[<sup>1</sup>](#1)

### The `async` keyword
The `async` function declaration defines an asynchronous function, which returns an `AsyncFunction` object. An asynchronous function is a function which operates asynchronously via the event loop, using an implicit `Promise` to return its result. But the syntax and structure of your code using async functions is much more like using standard synchronous functions.

### The `await` keyword
An async function can contain an `await` expression that pauses the execution of the async function and waits for the passed Promise's resolution, and then resumes the async function's execution and returns the resolved value.

Remember, the `await` keyword is only valid inside async functions. If you use it outside of an async function's body, you will get a SyntaxError.


## Syntax

```javascript
async function name([param[, param[, ... param]]]) {
   [statements...]
}
```

### Return value
A Promise which will be resolved with the value returned by the async function, or rejected with an uncaught exception thrown from within the async function.


### Promise Example
```javascript
function connect() {

  return new Promise((resolve, reject) => {

    asyncDBconnect('http://localhost:1234')
      .then(asyncGetSession)
      .then(asyncGetUser)
      .then(asyncLogAccess)
      .then(result => resolve(result))
      .catch(err => reject(err))

  });
}

// run connect (self-executing function)
(() => {
  connect();
    .then(result => console.log(result))
    .catch(err => console.log(err))
})();
```

To rewrite this using `async/await`:
1. The outer function must be preceded by an `async` statement
1. Calls to asynchronous Promise-based functions must be preceded by `await` to ensure processing completes before the next command executes.


### Async rewrite
```javascript
async function connect() {

  try {
    const
      connection = await asyncDBconnect('http://localhost:1234'),
      session = await asyncGetSession(connection),
      user = await asyncGetUser(session),
      log = await asyncLogAccess(user);

    return log;
  }
  catch (e) {
    console.log('error', err);
    return null;
  }

}

// run connect (self-executing async function)
(async () => { await connect(); })();
```

* `await` effectively makes each call appear as though it’s synchronous, while not holding up JavaScript’s single processing thread. 
* In addition, async functions always return a Promise so they, in turn, can be called by other async functions.


## Benefits
* The syntax is cleaner. There are fewer brackets and less to get wrong.
* Debugging is easier. Breakpoints can be set on any await statement.
* Error handling is better. try/catch blocks can be used in the same way as synchronous code.
* Support is good. It’s implemented in all browsers (except IE and Opera Mini) and Node 7.6+.

### Caveats
* `async/await` still relies on Promises, which ultimately rely on callbacks. You’ll need to understand how Promises work.
* `Promise.all()` is more efficient than using a series of unrelated `await` commands.


## Asynchronous Awaits in Synchronous Loops
The following will not work:

```javascript
async function process(array) {
  for (let i of array) {
    await doSomething(i);
  }
}


async function process(array) {
  array.forEach(async i => {
    await doSomething(i);
  });
}
```

The loops themselves remain synchronous and will always complete before their inner asynchronous operations.

ES2018 introduces asynchronous iterators, which are just like regular iterators except the next() method returns a Promise. Therefore, the await keyword can be used with for … of loops to run asynchronous operations in series. for example:

```javascript
async function process(array) {
  for await (let i of array) {
    doSomething(i);
  }
}
```

However, until asynchronous iterators are implemented, it’s possibly best to map array items to an async function and run them with Promise.all(). For example:

```javascript
const
  todo = ['a', 'b', 'c'],
  alltodo = todo.map(async (v, i) => {
    console.log('iteration', i);
    await processSomething(v);
});

await Promise.all(alltodo);
```

This has the benefit of running tasks in parallel, but it’s not possible to pass the result of one iteration to another, and mapping large arrays could be computationally expensive.


## Error handling
`async` functions will silently exit if you omit a `try/catch` around any `await` which fails. If you have a long set of asynchronous `await` commands, you may need multiple try/catch blocks.

## Transpiling
Using babelify 7.x:
1. Install `@babel/plugin-transform-async-to-generator`
1. Add `@babel/plugin-transform-async-to-generator` to "plugins" in `.babelrc`.
   ```json
   {
     "presets": ["@babel/preset-env"],
     "plugins": [
       ["@babel/plugin-proposal-decorators", { "legacy": true }],
       "@babel/plugin-transform-async-to-generator"
     ]
   }
   ```


## Notes
1. <a name="1"></a>The purpose of async/await functions is to simplify the behavior of using promises synchronously and to perform some behavior on a group of Promises. Just as Promises are similar to structured callbacks, async/await is similar to combining generators and promises.


## References
* https://www.sitepoint.com/flow-control-callbacks-promises-async-await/
* https://github.com/babel/babel/issues/7113
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

## Related
* [Promises](promises)