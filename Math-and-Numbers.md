## New Methods
These are all static methods of `Number`.

### `Number.isInteger()`
Returns true/false for whether the specified value is an integer. 


### `Number.isFinite(value)`
For this reason, in ECMAScript 6 there’s a method called isFinite() that belongs to Number. Its syntax is the following:

Number.isFinite(value)
The `value` is the value you want to test. Unlike the existing `window.isFinite()`, it will not convert non-numbers to numbers, and will not return misleading trues.[1](#1)

```javascript
// prints 'true'
console.log(Number.isFinite(10));

// prints 'true'
console.log(Number.isFinite(Number.MAX_VALUE));

// prints 'false'
console.log(Number.isFinite(null));

// prints 'false'
console.log(Number.isFinite([]));
```


### `Number.isNaN(value)`
* Returns true/false for whether the specified value is `NaN`.
* Unlike the existing `isNaN()`, it will not convert non-numbers to numbers, and will not return misleading trues.[2](#2)



### `Number.parseInt()` and `Number.parseFloat()`
These already existed in a previous version of ECMAScript, but aren’t different from their old global version. So you can use them in the same way you’ve done so far and you can expect the same results. The purpose of adding these methods to `Number` is the modularization of globals.

## Notes
1. <a name="1"></a>`window.isFinite()` also tests if a value passed is a finite number or not. Unfortunately, it also returns `true` for values that converted to a number will be a finite number. For example:

   ```javascript
   // prints 'true'
   console.log(window.isFinite(null));

   // prints 'true'
   console.log(window.isFinite([]));
   ```
1. <a name="2"></a>This is the same issue with `window.isFinite()`.


## References
* https://www.sitepoint.com/es6-number-methods/