## Iterables
An object is deemed ``iterable`` if it has an implementation for the Symbol.iterator property. 

* Some built-in types have Symbol.iterator property already implemented, including:

  * Array
  * Map
  * Set
  * String
  * Int32Array
  * Uint32Array

Symbol.iterator function on an object is responsible for returning the list of values to iterate on.

## References
* http://jsrocks.org/2015/09/javascript-iterables-and-iterators/
* https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html

## Related
* [Iterators](#iterators)