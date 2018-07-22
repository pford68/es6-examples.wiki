## Contents
* [Syntax](#syntax)
   * [Arrays](#destructuring-arrays)
      * [Ignoring values](#ignoring-values)
      * [Rest operator](#rest-operator)
   * [Objects](#destructuring-objects)
* [Uses](#uses)
   * [Easier Declaration](#easier-declaration)
   * [Variable Value Swapping](#variable-value-swapping)
   * [Returning Multiple Values from a Function](#returning-multiple-values-from-a-function)
   * [Regular Expression Handling](#regular-expression-handling)
   * [`For-of` Iteration](#for-of-iteration)

In essence, the ECMAScript 6 (ES2015) destructuring assignment allows you to extract individual items from arrays or objects and place them into variables using a shorthand syntax. 

## Syntax
### Destructuring arrays
When destructuring arrays into new variables (assigning the values to new variables), the new variables go in **brackets**:

For example:
```javascript
var myArray = ['a', 'b', 'c'];
const [one, two, three] = myArray;  // one = 'a', two = 'b', three = 'c'
```

#### Ignoring values
You can ignore certain values
```javascript
const [one, , three] = myArray;
// one = 'a', three = 'c'
```

#### Rest operator
You can use the rest operator `(...)` to extract remaining elements
```javascript
const [one, ...two] = myArray;
// one = 'a', two = ['b, 'c']
```

### Destructuring objects
When destructuring objects, the new variables go in **braces**.

#### This example assigns each value to the variable that matches the key
```javascript
var myObject = {
  one:   'a',
  two:   'b',
  three: 'c'
};

const {one, two, three} = myObject;
// one = 'a', two = 'b', three = 'c'

#### We can also assign properties to variables with any name
```javascript
const myObject = {
    firstName:   'a1',
    lastName:   'b1',
    middle: 'c1'
};

// ES6 destructuring example
const {firstName: first, lastName: second, middle: third} = myObject;
console.log(first, second, third);
```
* Note that, in the variable declarations, the new variables are in key/value pairs:
   * The new variable is the value.
   * The key matches a key in the object.
   * The variable is assigned the value of the matching key (the key that matches its key) in the object.

### Use parentheses around the destructuring statement if variables are already declared
```javascript
// THIS WORKS
({ a, b, c } = myObject);
```

#### The following would throw an error:
```javascript
{ a, b, c } = myObject;
```

You can’t start a statement with a curly brace because it that begins code blocks.

## Uses
### Easier Declaration
Variables can be declared without explicitly defining each value:

```javascript
// ES5
var a = 'one', b = 'two', c = 'three';

// ES6
const [a, b, c] = ['one', 'two', 'three'];
```

### Variable Value Swapping
Swapping values in ES5 requires a temporary third variable, but it’s far simpler with destructuring:

```javascript
var a = 1, b = 2;

// ES5 swap
var temp = a;
a = b;
b = temp;

// a = 2, b = 1

// ES6 swap back
[a, b] = [b, a];

// a = 1, b = 2
You’re not limited to two variables; any number of items can be rearranged, e.g.

// rotate left
[b, c, d, e, a] = [a, b, c, d, e];
```

### Returning Multiple Values from a Function
Functions can only return one value, but that can be a complex object or multi-dimensional array. Destructuring assignment makes this more practical, e.g.

```javascript
function f() {
  return [1, 2, 3];
}

const [a, b, c] = f();
// a = 1, b = 2, c = 3
```

### Regular Expression Handling
Regular expressions functions such as `match` return an array of matched items, which can form the source of a destructuring assignment:

```javascript
const [a, b, c, d] = 'one two three'.match(/\w+/g);

// a = 'one', b = 'two', c = 'three', d = undefined
```

### `For-of` Iteration
Consider an array of book information:

```javascript
const books = [
  {
    title: 'Full Stack JavaScript',
    author: 'Colin Ihrig and Adam Bretz',
    url: 'http://www.sitepoint.com/store/full-stack-javascript-development-mean/'
  },
  {
    title: 'JavaScript: Novice to Ninja',
    author: 'Darren Jones',
    url: 'http://www.sitepoint.com/store/leaern-javascript-novice-to-ninja/'
  },
  {
    title: 'Jump Start CSS',
    author: 'Louis Lazaris',
    url: 'http://www.sitepoint.com/store/jump-start-css/'
  },
];
```

The ES6 `for-of` is similar to `for-in`, except that it extracts each value rather than the index/key, e.g.
```javascript
for (const b of books) {
  console.log(b.title + ' by ' + b.author + ': ' + b.url);
}
```

Destructuring assignment provides further enhancements, e.g.
```javascript
for (const {title, author, url} of books) {
  console.log(title + ' by ' + author + ': ' + url);
}
```


## References
* https://www.sitepoint.com/es6-destructuring-assignment/