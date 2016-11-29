## Contents
* [Iterable Objects](#iterable-objects)
* [Iterable Interface](#iterable-interface)
* [Iterators](#iterators)

## Iterable Objects
An object is deemed ``iterable`` if it has an implementation for the Symbol.iterator property. 

* Some built-in types have Symbol.iterator property already implemented, including:

  * Array
  * Map
  * Set
  * String
  * Int32Array
  * Uint32Array

Symbol.iterator function on an object is responsible for returning the list of values to iterate on.

### Examples
```javascript
let iterable = [1, 2, 3];
for (let item of iterable) {
    console.log(item); // 1, 2, 3
}

let iterable2 = new Set([4, 5, 6]);
for (let item of iterable2) {
    console.log(item); // 4, 5, 6
}

let iterable3 = '789';
for (let item of iterable3) {
    console.log(item); // '7', '8', '9'
}
```

The [for-of](Control-Structures#forof) statement accepts any iterable object, thus providing an uniform iteration syntax to completely distinct data structures by making use of the Iterable interface they implement.

## Iterable Interface

## Iterators

## References
* http://jsrocks.org/2015/09/javascript-iterables-and-iterators/
* https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html

## Related
* [Control Structures](Control-Structures)