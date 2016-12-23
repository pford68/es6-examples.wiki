## Description

```javascript
myFunction(...iterableObj);
```

The spread operator (`...`) allows an expression to be expanded in places where multiple arguments (for function calls), multiple elements (for array literals) or multiple variables (for destructuring assignment) are expected.

## Function Calls

### Example:  A better `apply()`

`Function.prototype.apply` is frequently used to pass an array as the arguments to a function.

```javascript
function myFunction(x, y, z) { }
var args = [0, 1, 2];
myFunction.apply(null, args);
```

With ES2015 spread you can now write the above as:

```javascript
function myFunction(x, y, z) { }
var args = [0, 1, 2];
myFunction(...args);
```

## References
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator