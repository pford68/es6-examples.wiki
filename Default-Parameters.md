In ES6 you can assign a default value to a parameter in the function declaration.

Previously the general strategy for setting defaults was to test parameter values in the body of the function and assign a value if they are undefined.  With default parameters, the check in the function body is no longer necessary. Now, you can simply put 1 as the default value for b in the function head:

```javascript
function multiply(a, b = 1) {
  return a*b;
}

multiply(5); // 5
```

## Syntax
```javascript
function [name]([param1[ = defaultValue1 ][, ..., paramN[ = defaultValueN ]]]) {
   statements
}
```

## Notes
* Even if you pass explicitly pass ``undefined`` to a parameter with a default value, the default parameter will be used.
* Default parameters are evaluated at call time, so unlike e.g. in Python, **a new object is created each time the function is called**.  
  * In the following example, a new array is created and assigned to the second parameter each time ``append()`` is called without an actual second parameter.

    ```javascript
    function append(value, array = []) {
      array.push(value);
      return array;
    }

    append(1); //[1]
    append(2); //[2], not [1, 2]
    ```
* In function declarations, you **can** have parameters without defaults **after** parameters with defaults in the parameter list.  (This used to throw an error.)
* Default parameter values can use default values from earlier parameters in the parameter list.
* You can use default value assignment with the destructuring assignment notation:

   ```javascript
   function f([x, y] = [1, 2], {z: z} = {z: 3}) { 
     return x + y + z; 
   }

   f(); // 6
   ```

## References
* [Default Parameters on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)