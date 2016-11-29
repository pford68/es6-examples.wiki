## Contents
* [Creating](#creating)
* [Exporting](#exporting)
* [Importing](#importing)
* [Structuring Modules](#structuring)
* [Module Loaders](#module-loaders)

## Creating
There isn't much to this.  Just create a file and export the variables/functions/classes that you want to share with other modules/files.  Those other modules/files import the variables/functions/classes that they want to use from the imported module.
* Modules can import other modules.
* Imports must be top-level statements:  that is, they cannot occur within functions in a file.
* Imports can occur anywhere within the top-level of the file: that is, they don't have to be at the beginning of the file.  
   * Regardless of position, they are executed before other code.
   * So the imported names will be available when needed.
* A module does not have to export anything.  In that case, when another module imports it, the importing module (1) simply calls ``import <path-to-module>``, and (2) the code in the imported module is executed immediately on import.
   * Do this for modules containing code that you simply want to executed, not create an API.

## Exporting
### Syntax
* Basic: ``export {name1, ...}``
  * Example: ``export { myUserProxy };``
* Export a default function:  ``export default function(){...}``
  * Example: 
    ```javascript
    'use strict';

    export default function(){
       let myArray = ['a', 'b', 'c'];
       let [one, two, three] = myArray;

       console.log('Destructuring!!!!!');
       console.log(myArray);
       console.log(one, two. three);
    }
    ``` 
    * You can then import this, assign to a variable, and use the function.

       ```javascript
       import destructure from '../arrays/destructuring';
       destructure();
       ```

## Importing
### Syntax
* Basic: ``import {name1, ...} from "<path-to-file>"``
   * Example:  ``import {sum, square, variable, MyClass} from './MyGreatModule';``
   * The path to the imported file is relative to the current file.
* ``import "<path-to-file>"``
   * Example: ``import './destructuring```
   * Imports the file and executes its body.
* ``import <function-name> from <path-to-file>``
   * Imports a file with that exports a default function, then assigns that function to "function-name."
   * Example:
     ```javascript
     //------ myFunc.js ------
     export default function () {} // no semicolon!

     //------ main1.js ------
     import myFunc from 'myFunc';
     myFunc();
     ```

## Structuring
### Re-export to extend
A common JS pattern is to augment (mix extensions into) the original object, similar to how JQuery plugins work. However, modules do not merge like global namespace objects would. The recommended solution is to not mutate the original object, but rather export a new entity that provides the new functionality.[3](#reimport-to-extend)

Original Class:  Calculator.js
```javascript
export class Calculator {
  // Class body is unimportant in this example.
}
```

Subclass:  ProgrammerCaclulator.js
```javascript
import { Calculator } from "./Calculator";

class ProgrammerCalculator extends Calculator {
   // Class body unimportant in this example
}

// Export the new extended calculator as Calculator
export { ProgrammerCalculator as Calculator };

```


## Module Loaders
TBD

## References
* http://exploringjs.com/es6/ch_modules.html
* [Structuring ES6 Modules](http://www.jisaacks.com/how-i-structure-my-es6-modules/)
* https://www.typescriptlang.org/docs/handbook/modules.html

## Notes
1. <a name="reimport-to-extend"></a>https://www.typescriptlang.org/docs/handbook/modules.html