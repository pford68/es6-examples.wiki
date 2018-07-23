Promises can be daunting, so ES2017 introduced async and await. While it may only be syntactical sugar, it makes Promises far sweeter, and you can avoid `.then()` chains altogether.[1](#1)

## The `async` keyword
The `async` function declaration defines an asynchronous function, which returns an `AsyncFunction` object. An asynchronous function is a function which operates asynchronously via the event loop, using an implicit `Promise` to return its result. But the syntax and structure of your code using async functions is much more like using standard synchronous functions.

## The `await` keyword
An async function can contain an `await` expression that pauses the execution of the async function and waits for the passed Promise's resolution, and then resumes the async function's execution and returns the resolved value.

Remember, the `await` keyword is only valid inside async functions. If you use it outside of an async function's body, you will get a SyntaxError.


## Syntax

```javascript
async function name([param[, param[, ... param]]]) {
   statements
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



## Notes
1. <a name="1"></a>The purpose of async/await functions is to simplify the behavior of using promises synchronously and to perform some behavior on a group of Promises. Just as Promises are similar to structured callbacks, async/await is similar to combining generators and promises.



## References
* https://www.sitepoint.com/flow-control-callbacks-promises-async-await/
* https://github.com/babel/babel/issues/7113
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

## Related
* [Promises](promises)