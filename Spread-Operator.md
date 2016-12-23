## Description

```javascript
myFunction(...iterableObj);
```

The spread operator (`...`) allows an expression to be expanded in places where multiple arguments (for function calls), multiple elements (for array literals) or multiple variables (for destructuring assignment) are expected.

## Only for iterables

Note that the spread operator can be applied only to iterable objects:

```javascript
var obj = {"key1":"value1"};
var array = [...obj]; // TypeError: obj is not iterable
```

## Function Calls

### Example:  A better `apply()`

`Function.prototype.apply` is frequently used to pass an array as the arguments to a function.  But with ES2015, you don't need to use `apply()` for that anymore.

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

Now with spread operator, an array (like `args` above) can be passed to a function, and each of its elements will be used as a separate argument in the function call.

* Note that any argument in the parameter list can use the spread operator, and it can be used multiple times in a function call:

  ```javascript
  function myFunction(v, w, x, y, z) { }
  var args = [0, 1];
  myFunction(-1, ...args, 2, ...[3]);   // Equivalent to myFunction(-1, 0, 1, 2, 3)
  ```

## Arrays
The spread operator can be used to make splicing, copying, joining, and adding elements to arrays simpler and more succinct.

### Copying an array

```javascript
var arr = [1,2,3];
var arr2 = [...arr]; // like arr.slice()
arr2.push(4); 

// arr2 becomes [1,2,3,4]
// arr remains unaffected
```

### Joining Arrays

Below, we are using `push()` to join two arrays, adding the second to the first (not creating a new array).  Previously this had to be done with `Array.prototype.push.apply(arr1, arr2)` to get the desired effect.

```
var arr1 = [0, 1, 2];
var arr2 = [3, 4, 5];
arr1.push(...arr2);     // arr1 is [0,1,2,3,4,5]
```

## Constructors
Yes, the spread operator can now be used with constructors:

```javascript
var dateFields = readDateFields(database);
var d = new Date(...dateFields);
```

## Spread vs. Rest
Rest operator looks exactly like the spread syntax, and is used for destructuring arrays and objects. In a way, Rest elements are the opposite of spread elements - spread elements 'expands' an array into its elements, and rest elements collects multiple elements and 'condenses' into a single element.  See [Rest Parameters](Rest-Parameters).

## Notes
1. Typically the spread operators in ES2015 goes one level deep while copying an array. Therefore, they are unsuitable for copying multidimensional arrays. It's the same case with `Object.assign()` and Object spread operators. 

   * Example:

     ```javascript
     var a =[[1], [2], [3]];
     var b = [...a];
     b.shift().shift();// a is now [[], [2], [3]]
     ```


## References
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator

## Related
* [Rest Parameters](Rest-Parameters)
