## Contents
* [New methods](#new-methods)
* [Template Strings](#template-strings)
* [Multi-line Strings](#multi-line-strings)

## New Methods
### `String.prototype.startsWith(string`_, position = 0_`)`
* Takes a String as input.
* Returns true/false
* The `position` parameter is the position (in the calling string) at which to start the search, defaults to 0.
### `String.prototype.endsWith(string`_, position = 0_`)`
* Takes a String as input.
* Returns true/false
* The optional `position` parameter is the position (in the calling string) at which to stop the search, defaults to the last character.
### `String.prototype.includes(string`_, position = 0_`)`
Basically like Java's `String.contains()`
* Takes a string as input.
* Returns true/false for whether the input string is contained in the calling string.
* The optional `position` parameter is the position (in the calling string) at which to start the search, defaults to 0.


#### Syntax
```javascript
String.prototype.includes(searchString[, position]);
```

#### Example
```javascript
const str = 'Hello everybody, my name is Aurelio De Rosa.';
let result = str.includes('Aurelio');

// prints "true"
console.log(result);

result = str.includes('Hello', 10);

// prints "false"
console.log(result);
```


### `String.prototype.repeat(int)`
Repeats the string the specified number of times.
* If you pass zero you’ll obtain an empty string.
* If you pass a negative number or infinity you’ll obtain a `RangeError`.

```javascript
const str = 'hello';
let result = str.repeat(3);

// prints "hellohellohello"
console.log(result);

result = str.repeat(0);

// prints ""
console.log(result);
```



## Template Strings
String interpolation for JavaScript

```javascript
// String interpolation
var name = "Bob", time = "today";
`Hello ${name}, how are you ${time}?`

let employee = { id: 5, occupation: 'Software Developer'};
let msg = `Employee #${employee.id} is a ${employee.occupation}.`;
console.log(msg);
```

### Syntax
* Enclose the template string in single backticks
* The variable to be interpolated is prefaced with a $ and enclosed in braces.
* The interpolated variable can be a standalone variable or an object with property (e.g., ${employee.id}).

## Multi-line Strings
Strings can span multiple lines if they are enclosed in single backticks.

```javascript
// Multiline strings
`In JavaScript this is
 not legal.`;
```

## References
* https://www.sitepoint.com/es6-string-methods-string-prototype/