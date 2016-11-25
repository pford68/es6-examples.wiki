## Avoid IIFEs in ES6
A lot of the reasons for creating IIFEs previously have disappeared in ES6.  We no longer need them to create modules or to restrict the scope of variables.

### Replace an IIFE with a block

In ES5, you had to use an IIFE if you wanted to keep a variable local:

```javascript
(function () {  // open IIFE`
    `var tmp = ···;`
    `···`
`}());  // close IIFE

console.log(tmp); // ReferenceError
```

In ECMAScript 6, you can simply use a block and a ``let`` or ``const`` declaration:

```javascript
{  // open block
    let tmp = ···;
    ···
}  // close block

console.log(tmp); // ReferenceError
```

### Replace an IIFE with a module
#### ES5 and below (old way)
In ECMAScript 5 code that doesn’t use modules via libraries (such as RequireJS, browserify or webpack), the revealing module pattern is popular, and based on an IIFE. Its advantage is that it clearly separates between what is public and what is private:

```javascript
var my_module = (function () {
    // Module-private variable:
    var countInvocations = 0;

    function myFunc(x) {
        countInvocations++;
        ···
    }

    // Exported by module:
    return {
        myFunc: myFunc
    };
}());
```

This module pattern produces a global variable and is used as follows:

```javascript
my_module.myFunc(33);
```

#### ES6 (new way)
In ECMAScript 6, modules are built in, which is why the barrier to adopting them is low:

```javascript
// my_module.js

// Module-private variable:
let countInvocations = 0;

export function myFunc(x) {
    countInvocations++;
    ···
}
```

This module **does not** produce a global variable and is used as follows:

```javascript
import { myFunc } from 'my_module.js';

myFunc(33);
```

## References
* http://exploringjs.com/es6/ch_callables.html#sec_iifes-in-es6