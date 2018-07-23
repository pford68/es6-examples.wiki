## Contents
* [Description](#description)
* [Syntax](#syntax)
   * [Callbacks](#callbacks)
* [Use Cases](#use-cases)
* [Promise Chaining](#promise-chaining)
  * [Transforming Results](#transforming-results)
  * [Pausing The Chain](#pausing-the-chain)
* [Handling Errors](#handling-errors)
* [Controlling Task Execution](#controlling-task-execution)
  * [Resolved Promises Do Not Execute Immediately](#resolved-promises-do-not-execute-immediately)
* [Controlling Execution Order](#controlling-execution-order)
* [Static Methods](#static-methods)
* [Instance Properties](#instance-properties)
* [Instance Methods](#instance-methods)
* [Examples](#examples)
   * [Ajax](#ajax)
   * [``Promise.all()``](#promiseall)
   * [``setTimeout()``](#settimeout)
* [Unit Testing](#unit-testing)

## Description
A Promise is a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers to an asynchronous action's eventual success value or failure reason. This lets asynchronous methods return values like synchronous methods: instead of the final value, the asynchronous method returns a promise for the value at some point in the future.

A Promise is in one of these states:

* pending: initial state, not fulfilled or rejected.
* fulfilled: meaning that the operation completed successfully.
* rejected: meaning that the operation failed.

What makes Promises so useful for asynchronous functions (with one-off results) is that once a Promise is settled, it doesn’t change anymore. Furthermore, there are never any race conditions, because it doesn’t matter whether you invoke ``then()`` or ``catch()`` before or after a Promise is settled:

* Reactions that are registered with a Promise before it is settled, are notified of the settlement once it happens.
* Reactions that are registered with a Promise after it is settled, receive the cached settled value “immediately” (their invocations are queued as tasks).



### Status
The ``Promise.status`` property, which is **code-inaccessible and private**, gives information about these states. Once a promise is rejected or fulfilled, this status gets permanently associated with it. 
* This means a promise can succeed or fail only once. 
* If the promise has already been fulfilled and later you attach a ``then()`` to it, the success callback will be correctly called. 
* So, in the world of promises, we are not interested in knowing when the promise is settled. We are only concerned with the final outcome of the promise.

## Syntax

```javascript
new Promise( /* executor */ function(resolve, reject) { ... } );
```
* The _executor_ is function that is passed with the arguments resolve and reject. 
* The executor function is executed immediately by the Promise implementation, passing resolve and reject functions (the executor is called before the Promise constructor even returns the created object). 
* The resolve and reject functions, when called, resolve or reject the promise respectively. 
* The executor normally initiates some asynchronous work and then, once that completes, calls either the resolve or reject function to resolve the promise or else reject it if an error occurred.
* If an error is thrown in the executor function, the promise is rejected. The return value of the executor is ignored.

Example:
```javascript
const p = new Promise(
    function (resolve, reject) { // (A)
        ···
        if (···) {
            resolve(value); // success
        } else {
            reject(reason); // failure
        }
    });
```

### Callbacks
* Callbacks should return results.[1](#callback-results)

  What gets alerted when you run the following code?
   
  ```javascript
   var p = new Promise(function(resolve, reject) {
      resolve("hello world");
   });

   p.then(function(str) {})
    .then(function(str) {
      alert(str);
   });
   ```

   The alert in the second ``then()`` does not display anything. This is because callbacks, in the context of promises, aren’t so much callbacks as they are transformers of results. **The promise expects your callback to either return the same result or a replacement, which then gets passed on to the next callback.**

## Use Cases
* Ajax
* Preloading images in parallel
* setTimeouts and other asynchronous operations

## Promise Chaining
Promises can be chained.

```javascript
var promise = getPromise('some url here');

promise.then(function(result) {
  //we have our result here
  return getPromise(result); //return a promise here again
}).then(function(result) {
  //handle the final result
});
```

However, note that each ``then()`` call returns a forked Promise.  That not only allows ``then()`` calls to be chained, but forms a Chain of Responsibility that is terminated when any ``then()`` in the chain fails. 

Thus, the following are **not** equivalent:

```javascript
// Exhibit A
var p = new Promise(/*...*/);
p.then(func1);
p.then(func2);

// Exhibit B
var p = new Promise(/*...*/);
p.then(func1)
.then(func2);
```

* In the first case, func2 will still be called if func1 throws an exception.
* In the second case, if func1 throws an exception, func2 will not be called.

### Transforming Results
Note that you can use a series of ``then()`` calls and callbacks to transform results:

```javascript
var feetToMetres = function(ft) { return ft*12*0.0254 };

var p = new Promise(/*...*/);

p.then(feetToMetres)
.then(function(metres) {
  alert(metres);
});
```

### Pausing The Chain
Promises can be paused.  Just because you are already executing inside a ``then()`` function, doesn’t mean you can’t pause it to complete something else first. To pause the current promise, or to have it wait for the completion of another promise, simply return another promise from within ``then()``.

```javascript
var p = new Promise(/*...*/);

p.then(function(str) {
  if(!loggedIn) {
    return new Promise(/*...*/);
  }
})
.then(function(str) {
  alert("Done.");
})
```
In this example, the alert will not be shown until the new promise has been resolved. This is a convenient way to introduce additional dependencies inside an existing asynchronous code path. For example, you may find that the user session has timed out and you may want to initiate a secondary login before continuing on with the previous code path.



## Handling Errors
The ``then()`` function takes two callbacks as arguments. The second one will be called if the promise was rejected. But, we also have a ``catch()`` function which can be used to handle promise rejection, as shown below. 

```javascript
promise.then(function(result) {
  console.log('Got data!', result);
}).catch(function(error) {
  console.log('Error occurred!', error);
});
```

Note that ``catch()`` is simply a more convenient (and recommended) alternative to calling `then()`. That is, the following two invocations are equivalent:

```javascript
promise.then(
    null,
    error => { /* rejection */ });

promise.catch(
    error => { /* rejection */ });
```

## Controlling Task Execution
``Promise.resolve()`` creates a new Promise object that always resolves. This means if you create a Promise with this technique and attach a then() to it, the success callback will always be called. You can also pass an argument to resolve() which becomes the fulfillment value of the Promise. If nothing is passed, the fulfillment value is undefined. 

Similarly, ``Promise.reject()`` creates a Promise object which always rejects. 

```javascript
Promise.resolve('this always resolves').then(function(data) {
  alert(data); //this is called
});

Promise.reject('this always rejects').then(function(data) {
  alert(data); // this is never called
}).catch(function(err) {
  alert(err); //this is called
});
```

### Resolved Promises Do Not Execute Immediately
This is a potential gotcha.  Merely calling ``resolve()`` in a Promise does not cause it to execute immediately.  Thus, the following code will not work as expected[2](#resolve-not-immediate):

```javascript
function runme() {
  var i = 0;

  new Promise(function(resolve) {
    resolve();
  })
  .then(function() {
    i += 2;
  });
  alert(i);  //This will not show "2" as you might expect.
}
```

You may think it will alert 2, since the promise is resolved immediately and the then() function is executed immediately (synchronously). However, the promise specification requires all calls to be forcefully asynchronous in an effort to be uniform. Therefore, the alert is called before the value of i is modified.

## Controlling Execution Order
The order in which Promises are fulfilled is indeterminate[2](#indeterminate) which means that a seriea of Promises will execute in a different order each time, which isn't always what you want. 

We can enforce ordering in two ways:

1. We can create a Promise only when the previous Promise has been fulfilled. 
1. We can use ``Promises.all()`` to create one single Promise that resolves only when each Promise in the series has been fulfilled and passes the fulfillment values in order.

The fulfillment value of this Promise is the array of fulfillment values of each Promise, **with the order maintained.** So, once the Promise fulfills we can simply iterate over the array of data and extract the data. Also note that **if any Promise in the array is rejected, the returned new Promise is rejected with that rejection value**.

## Static Methods
* ``all(iterable)``
  * Returns a promise that either fulfills when all of the promises in the iterable argument have fulfilled or rejects as soon as one of the promises in the iterable argument rejects. 
  * If the returned promise fulfills, it is fulfilled with an array of the values from the fulfilled promises in same order as defined in the iterable. 
  * If the returned promise rejects, it is rejected with the reason from the first promise in the iterable that rejected. 
  * This method can be useful for aggregating results of multiple promises.
* ``race(iterable)``
  * Returns a promise that fulfills or rejects as soon as one of the promises in the iterable fulfills or rejects, with the value or reason from that promise.
* ``reject(reason)``
  * Returns a Promise object that is rejected with the given reason.
* ``resolve(value)``
  * Returns a Promise object that is resolved with the given value. 
  * If the value is a thenable (i.e. has a then method), the returned promise will "follow" that thenable, adopting its eventual state; otherwise the returned promise will be fulfilled with the value. 
  * Generally, if you don't know if a value is a promise or not, Promise.resolve(value) it instead and work with the return value as a promise.


## Instance Properties
* ``constructor``
  * The function that created an instance's prototype. This is the Promise function by default.

### Instance Methods
* ``catch(onRejected)``
  * Appends a rejection handler callback to the promise, and returns a new promise resolving to the return value of the callback if it is called, or to its original fulfillment value if the promise is instead fulfilled.
* ``then(onFulfilled [, onRejected])``
  * Appends fulfillment and rejection handlers to the promise, and returns a new promise resolving to the return value of the called handler, or to its original settled value if the promise was not handled (i.e. if the relevant handler onFulfilled or onRejected is not a function).
  * The second parameter is optional.  You can use ``catch()`` instead.

## Examples
### Ajax

```javascript
var promise = new Promise(function(resolve, reject) {
    var request = new XMLHttpRequest();

    request.open('GET', 'http://api.icndb.com/jokes/random');
    request.onload = function() {
      if (request.status == 200) {
        resolve(request.response); // we got data here, so resolve the Promise
      } else {
        reject(Error(request.statusText)); // status is not 200 OK, so reject
      }
    };

    request.onerror = function() {
      reject(Error('Error fetching data.')); // error occurred, reject the  Promise
    };

    request.send(); //send the request
  });

  console.log('Asynchronous request made.');

  promise.then(function(data) {
    console.log('Got data! Promise fulfilled.');
    document.getElementsByTagName('body')[0].textContent = JSON.parse(data).value.joke;
  }, function(error) {
    console.log('Promise rejected.');
    console.log(error.message);
  });
```

### ``Promise.all()``

```javascript
function fetchMovies() {
  var titles = document.getElementById('titles').value.split(',');
  var promises = [];

  for (var i in titles) {
    promises.push(getMovie(titles[i])); // push the Promises to our array
  }

  Promise.all(promises).then(function(dataArr) {
    dataArr.forEach(function(data) {
      var img = JSON.parse(data)[0].poster.imdb;

      document.getElementById('movies').innerHTML = document.getElementById('movies').innerHTML + '<img src="' + img + '"/>';
    });
  }).catch(function(err) {
    console.log(err);
  });
}
```

### ``setTimeout()``
```javascript
var p3 = new Promise((resolve, reject) => {
    setTimeout(resolve, 3000, "three");
});
p3.then(function(data){
    console.log('setTimeout, simple', data)  ;
});
```

## Unit Testing
TBD:  see https://www.sitepoint.com/promises-in-javascript-unit-tests-the-definitive-guide/


## References
* [Promises on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* https://www.sitepoint.com/overview-javascript-promises/
* https://www.sitepoint.com/deeper-dive-javascript-promises/
* https://www.sitepoint.com/preloading-images-in-parallel-with-promises/
* https://www.sitepoint.com/promises-in-javascript-unit-tests-the-definitive-guide/
* https://www.sitepoint.com/six-things-might-know-promises/
* http://exploringjs.com/es6/ch_promises.html

## Notes
1. <a name="callback-results"></a>https://www.sitepoint.com/six-things-might-know-promises/
1. <a name="resolve-not-immediate"></a>https://www.sitepoint.com/six-things-might-know-promises/
1. <a name="indeterminate"></a>https://www.sitepoint.com/deeper-dive-javascript-promises/

## Related
* [Async/Await](#async-and-await)