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