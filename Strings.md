## New Methods
### `String.prototype.startsWith()`
* Takes a String as input.
* Returns true/false
### `String.prototype.endsWith()`
* Takes a String as input.
* Returns true/false
### `String.prototype.includes()`
Basically like Java's `String.contains()`
* Takes a string as input.
* Returns true/false for whether the input string is contained in the calling string.

#### Syntaz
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