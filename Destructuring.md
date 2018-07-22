In essence, the ECMAScript 6 (ES2015) destructuring assignment allows you to extract individual items from arrays or objects and place them into variables using a shorthand syntax. 

## Syntax
### Destructuring an array
When destructuring arrays into new variables (assigning the values to new variables), the new variables go in **brackets**:

For example:
```javascript
var myArray = ['a', 'b', 'c'];
const [one, two, three] = myArray;  // one = 'a', two = 'b', three = 'c'
```

#### You can ignore certain values
```javascript
const [one, , three] = myArray;
// one = 'a', three = 'c'
```

#### You can use the rest operator (...) to extract remaining elements
```javascript
const [one, ...two] = myArray;
// one = 'a', two = ['b, 'c']
```

### Destructuring objects
When destructuring objects, the new variables go in **braces**:

```javascript
var myObject = {
  one:   'a',
  two:   'b',
  three: 'c'
};

const {one, two, three} = myObject;
// one = 'a', two = 'b', three = 'c'

## References
* https://www.sitepoint.com/es6-destructuring-assignment/