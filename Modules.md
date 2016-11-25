## Creating
There isn't much to this.  Just create a file and export the variables/functions/classes that you want to share with other modules/files.  Those other modules/files import the variables/functions/classes that they want to use from the imported module.
* Modules can import other modules.
* Imports must be top-level statements:  that is, they cannot occur within functions in a file.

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