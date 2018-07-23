Promises can be daunting, so ES2017 introduced async and await. While it may only be syntactical sugar, it makes Promises far sweeter, and you can avoid `.then()` chains altogether.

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

### Promise Example
```javascript
function getProcessedData(url) {
  return downloadData(url) // returns a promise
    .catch(e => {
      return downloadFallbackData(url)  // returns a promise
    })
    .then(v => {
      return processDataInWorker(v); // returns a promise
    });
}
```

### Async rewrite
```javascript
async function getProcessedData(url) {
  let v;
  try {
    v = await downloadData(url); 
  } catch(e) {
    v = await downloadFallbackData(url);
  }
  return processDataInWorker(v);
}
```

## References
* https://www.sitepoint.com/flow-control-callbacks-promises-async-await/
* https://github.com/babel/babel/issues/7113
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

## Related
* [Promises](promises)