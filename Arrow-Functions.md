Arrow function expressions have a shorter syntax than function expressions and do not bind their own ``this``, ``arguments``, ``super``, or ``new.target``. Arrow functions are always anonymous. These function expressions are best suited for **non-method** functions and they can not be used as constructors.

## Syntax
### Basic

```javascript
(param1, param2, …, paramN) => { statements }
(param1, param2, …, paramN) => expression
// equivalent to: (param1, param2, …, paramN) => { return expression; }

// Parentheses are optional when there's only one parameter:
(singleParam) => { statements }
singleParam => { statements }

// A function with no parameters requires parentheses:
() => { statements }
() => expression // equivalent to: () => { return expression; }
```

### Advanced

```javascript
// Parenthesize the body to return an object literal expression:
params => ({foo: bar})

// Rest parameters and default parameters are supported
(param1, param2, ...rest) => { statements }
(param1 = defaultValue1, param2, …, paramN = defaultValueN) => { statements }

// Destructuring within the parameter list is also supported
var f = ([a, b] = [1, 2], {x: c} = {x: a + b}) => a + b + c;
f();  // 6
```

## Shorter function syntax
In some functional patterns, shorter functions are welcome. Compare:

```javascript
var a = [
  "Hydrogen",
  "Helium",
  "Lithium",
  "Beryllium"
];

var a2 = a.map(function(s){ return s.length });

var a3 = a.map( s => s.length );
```

The syntax for ``a3`` is more concise.

## References
* https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions