## Creating

## Exporting

## Importing
### Syntax
* Basic:  ``import {name1, ...} from "<path-to-file>"``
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

## References
* http://exploringjs.com/es6/ch_modules.html
* [Structuring ES6 Modules](http://www.jisaacks.com/how-i-structure-my-es6-modules/)