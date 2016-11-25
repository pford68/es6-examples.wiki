## Contents
* [The problem with ``var``](#the-problem-with-var)
* [New variable declarations](#new-variable-declarations)
   * [``let``](#let)
   * [``const``](#const)
* [From IIFEs to Blocks](#from-iifes-to-blocks)
* [Recommendations](#recommendations)
* [References](#references)


## The problem with ``var``
In ES5, you declare variables via ``var``. Such variables are **function-scoped**, their scopes are the innermost enclosing functions. The behavior of ``var`` is occasionally confusing. This is an example:

```javascript
var x = 3;
function func(randomize) {
    if (randomize) {
        var x = Math.random(); // (A) scope: whole function
        return x;
    }
    return x; // accesses the x from line A
}
func(false); // undefined
```

That func() returns undefined may be surprising. You can see why if you rewrite the code so that it more closely reflects what is actually going on:

```javascript
var x = 3;
function func(randomize) {
    var x;
    if (randomize) {
        x = Math.random();
        return x;
    }
    return x;
}
func(false); // undefined
```

### ``let`` and ``const``
In ES6, you can additionally declare variables via ``let`` and ``const``. Such variables are **block-scoped**, *their scopes are the innermost enclosing blocks*. ``let`` is roughly a block-scoped version of var. ``const`` works like ``let``, but creates variables whose values can’t be changed.

``let`` and ``const`` behave more strictly and throw more exceptions (e.g. when you access their variables inside their scope before they are declared). Block-scoping helps with keeping the effects of code fragments more local (see the next section for a demonstration). And it’s more mainstream than function-scoping, which eases moving between JavaScript and other programming languages.

If you replace var with let in the initial version, you get different behavior:

```javascript
let x = 3;
function func(randomize) {
    if (randomize) {
        let x = Math.random();
        return x;
    }
    return x;
}
func(false); // 3
```

## New variable declarations
### ``let``
* Equivalent to a **block-scoped** version of ``var``.  It is the new ``var``, in short.
* Values are mutable.

### ``const``
* Declared constants, or variables whose values don't change.  
* Maybe a ``final`` variable is a better description becaue objects and arrays can be declared with ``const``.
* Block-scoped, like ``let``.
* In fact, it is exactly like ``let`` except that its values are immutable.


## From IIFEs to Blocks
In ES5, you had to use a pattern called IIFE (Immediately-Invoked Function Expression) if you wanted to restrict the scope of a variable tmp to a block:

```javascript
(function () {  // open IIFE
    var tmp = ···;
    ···
}());  // close IIFE

console.log(tmp); // ReferenceError
```

In ECMAScript 6, you can simply use a block and a ``let`` declaration (or a ``const`` declaration):

```javascript
{  // open block
    let tmp = ···;
    ···
}  // close block

console.log(tmp); // ReferenceError
```

## Recommendations
* Prefer ``const``. You can use it for all variables whose values never change.
* Otherwise, use ``let`` – for variables whose values do change.
* Avoid ``var``.[1](#let-is-not-the-new-var)

## References
* http://exploringjs.com/es6/ch_core-features.html#_from-var-to-letconst
* https://github.com/lukehoban/es6features#let--const

## Notes
1. <a name="let-is-not-the-new-var"></a>For push-back on this outlook, see https://davidwalsh.name/for-and-against-let.

   > ``let`` improves scoping options in JS, not replaces. ``var`` is still a useful signal for variables that are used throughout the function. Having both, and using both, means scoping intent is clearer to understand and maintain and enforce. That's a big win!