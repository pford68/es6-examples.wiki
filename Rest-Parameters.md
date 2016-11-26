The rest parameter syntax allows us to represent an indefinite number of arguments as an array.  If the last named argument of a function is prefixed with ..., it becomes an array whose elements from 0 (inclusive) to theArgs.length (exclusive) are supplied by the actual arguments passed to the function.

* You don't have to convert rest parameters to an array to use Array methods, as you do with ``arguments``.

## Syntax
```javascript
function(...varargs) {
  // ...
}

function(a, b, ...varargs) {
  // ...
}
```

In the second example, "varargs" would collect the third argument of the function (because the first one is mapped to a, and the second to b) **and all the subsequent arguments**.

## Difference between rest parameters and the arguments object

There are three main differences between rest parameters and the arguments object:

* Rest parameters are only the ones that haven't been given a separate name, while the arguments object contains all arguments passed to the function;
* The ``arguments`` object is not a real array, while rest parameters are Array instances, meaning methods like ``sort``, ``map``, ``forEach`` or ``pop`` can be applied on it directly;
* The ``argumentsa`` object has additional functionality specific to itself (like the callee property).

## Destructuring rest parameters

Rest parameters can be destructured, that means that their data can be extracted into distinct variables.

```javascript
function f(...[a, b, c]) {
  return a + b + c;
}

f(1)          // NaN (b and c are undefined)
f(1, 2, 3)    // 6
f(1, 2, 3, 4) // 6 (the fourth parameter is not destructured)
```

## References
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters