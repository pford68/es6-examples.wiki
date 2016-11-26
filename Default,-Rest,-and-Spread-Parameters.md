## Default Parameters
In ES6 you can assign a default value to a parameter in the function declaration.

Previously the general strategy for setting defaults was to test parameter values in the body of the function and assign a value if they are undefined.  With default parameters, the check in the function body is no longer necessary. Now, you can simply put 1 as the default value for b in the function head:

```javascript
function multiply(a, b = 1) {
  return a*b;
}

multiply(5); // 5
```

### Syntax
```javascript
function [name]([param1[ = defaultValue1 ][, ..., paramN[ = defaultValueN ]]]) {
   statements
}
```

## References
* [Default Parameters on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)