## Contents
* [Description](#description)
* [Syntax](#syntax)
* [Features](#features)
   * [Shorter syntax](#shorter-function-syntax)
   * [No new ``this``](#no-binding-of-this)
* [Gotchas](#gotchas)
* [More Examples](#more-examples)
* [References](#references)
* [Notes](#notes)

## Description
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

### Function body
Arrow functions can have either a "concise body" or the usual "block body".

In a concise body, only an expression is needed, and an implicit return is attached. In a block body, you must use an explicit return statement.

```javascript
var func = x => x * x;                  // concise syntax, implied "return"
var func = (x, y) => { return x + y; }; // with block body, explicit "return" needed
```


## Features
### Shorter function syntax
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

### No binding of ``this``
Arrow functions do not create their own ``this`` referring to themselves.  Instead, they inherit ``this`` from the enclosing context.  If the arrow function is contained in another function, then within the arrow function ``this`` refers to the enclosing function.  If the arrow function is a standalone function, then within the function ``this`` refers to either the window or to the global object.  

Until arrow functions, every new function defined its own this value (a new object in case of a constructor, undefined in strict mode function calls, the context object if the function is called as an "object method", etc.). This proved to be annoying with an object-oriented style of programming.

```javascript
function Person() {
  // The Person() constructor defines `this` as an instance of itself.
  this.age = 0;

  setInterval(function growUp() {
    // In non-strict mode, the growUp() function defines `this` 
    // as the global object, which is different from the `this`
    // defined by the Person() constructor.
    this.age++;
  }, 1000);
}

var p = new Person();
```
* Note:  As the comment states, in strict mode, a standalone function's ``this`` would ``undefined``, unless otherwise specified.[1](#this-strict-mode)  As we will see, in standalone (non-method) arrow functions, ``this`` is once again be ``window`` or the global object.

In ECMAScript 3/5, this issue was fixable by assigning the value in this to a variable that could be closed over, taking advantage of closure behavior.

```javascript
function Person() {
  var that = this;
  that.age = 0;

  setInterval(function growUp() {
    // The callback refers to the `that` variable of which
    // the value is the expected object.
    that.age++;
  }, 1000);
}
```

An arrow function does not create its own this context, so ``this`` has the original meaning from the enclosing context. Thus the following code works as expected.

```javascript
function Person(){
  this.age = 0;

  setInterval(() => {
    this.age++; // |this| properly refers to the person object
  }, 1000);
}

var p = new Person();
```

#### Relation with strict mode

Given that this is lexical, [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode) rules with regard to ``this`` are just ignored.

```javascript
var f = () => {'use strict'; return this};
f() === window; // or the global object....the result is TRUE.
```
The rest of strict mode rules apply normally.


## Gotchas
### Returning object literals
Keep in mind that returning object literals using the concise syntax params => {object:literal} will not work as expected:

```javascript
var func = () => {  foo: 1  };               // Calling func() returns undefined!
var func = () => {  foo: function() {}  };   // SyntaxError: function statement requires a name
```

This is because the code inside braces ({}) is parsed as a sequence of statements (i.e. foo is treated like a label, not a key in an object literal).

Instead, wrap the object literal in parentheses:

```javascript
var func = () => ({ foo: 1 });
```

## More Examples

```javascript
let callback;

callback = callback || function() {}; // ok
callback = callback || () => {};      // SyntaxError: invalid arrow-function arguments
callback = callback || (() => {});    // ok

// An empty arrow function returns undefined
let empty = () => {};

(() => "foobar")() // IIFE, returns "foobar" 

var simple = a => a > 15 ? 15 : a; 
simple(16); // 15
simple(10); // 10

let max = (a, b) => a > b ? a : b;

// Easy array filtering, mapping, ...

var arr = [5, 6, 13, 0, 1, 18, 23];
var sum = arr.reduce((a, b) => a + b);  // 66
var even = arr.filter(v => v % 2 == 0); // [6, 0, 18]
var double = arr.map(v => v * 2);       // [10, 12, 26, 0, 2, 36, 46]

// More concise promise chains
promise.then(a => {
  // ...
}).then(b => {
   // ...
});
```

## References
* https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions

## Notes
1. <a name="this-strict-mode"></a>See https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode.
   ``this`` in strict mode
   > Not only is automatic boxing a performance cost, but exposing the global object in browsers is a security hazard, because the global object provides access to functionality that "secure" JavaScript environments must restrict. Thus for a strict mode function, the specified this is not boxed into an object, and if unspecified, this will be undefined:

    > ```javascript
     "use strict";
     function fun() { return this; }
     console.assert(fun() === undefined);
     console.assert(fun.call(2) === 2);
     console.assert(fun.apply(null) === null);
     console.assert(fun.call(undefined) === undefined);
     console.assert(fun.bind(true)() === true);
     ```

   > That means, among other things, that in browsers it's no longer possible to reference the window object through this inside a strict mode function.
   