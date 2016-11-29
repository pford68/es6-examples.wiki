## Contents
* [Iterable Objects](#iterable-objects)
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

Examples:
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

## Iterators
Iterator objects are objects that implement the Iterator interface--meaning that they must have a `next()` method that returns a result object in the `{ value: Any, done: Boolean }` format. The first call to `next()` returns the result of the first iteration (e.g. the item at 0th index in an array). The `done` property signals when the iterator has been exhausted and no more values are available.

```javascript
let iterable = ['a', 'b', 'c'];

// Explicit "low-level" iterator consumption:
let iterator = iterable[Symbol.iterator]();
iterator.next(); // { value: 'a', done: false }
iterator.next(); // { value: 'b', done: false }
iterator.next(); // { value: 'c', done: false }
iterator.next(); // { value: undefined, done: true }

// for-of abstracts away iterator instantiation and consumption:
for (let item of iterable) {
    console.log(item); // 'a', 'b', 'c'
}

// A crude illustration of for-of's inner workings:
for (let _iterator = iterable[Symbol.iterator](), _result, item; _result = _iterator.next(), item = _result.value, !_result.done;) {
    console.log(item); // 'a', 'b', 'c'
}
```
The example above shows two different ways to iterate through an Iterable object:

1. Obtain the object's Iterator, then keep calling `next()`` on that Iterator to obtain the next value in the object.
1. Just use a ``for..of`` loop to iterate through the object, without having to get the Iterator yourself.

## References
* http://jsrocks.org/2015/09/javascript-iterables-and-iterators/
* https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html

## Related
* [Control Structures](Control-Structures)