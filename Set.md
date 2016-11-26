The Set is a collection of unique values.  
* They can be of any type, whether primitive values or object references.
* You can iterate through the elements of a set in insertion order. 
* A value in the Set may only occur once; it is unique in the Set's collection.

## Syntax
```javascript
new Set([iterable]);
```
* The Set constructor takes an Iterable object as input.
* The constructor **can** have zero parameters.
* If an iterable object is passed, all of its elements will be added to the new Set. null is treated as undefined.

## Methods/Propertes
See [Sets on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set).

* ``size``
   * Instance property
   * Returns the number of elements in the Set.
* ``add(value)``
* ``delete(value)``
* ``has(value)``
   * Returns true/false for whether an element is present with the given value in the Set object or not.
* ``clear()``
* ``forEach(callback[, thisArg])``
    * The callback function receives three parameters:
       * value: the value of the element processed
       * key: same as the value parameter
       * set: the Set object processed
* ``entries()``
* ``values()``
    * Returns a new Iterator object that contains the values for each element in the Set object in insertion order.
* ``keys()``
    * Yes, Set has a ``keys()`` method, but it returns the same thing as ``values()``.


## Example
```javascript
var mySet = new Set();

mySet.add(1);
mySet.add(5);
mySet.add("some text");
var o = {a: 1, b: 2};
mySet.add(o);

mySet.add({a: 1, b: 2}); // o is referencing a different object so this is okay

mySet.has(1); // true
mySet.has(3); // false, 3 has not been added to the set
mySet.has(5);              // true
mySet.has(Math.sqrt(25));  // true
mySet.has("Some Text".toLowerCase()); // true
mySet.has(o); // true

mySet.size; // 5

mySet.delete(5); // removes 5 from the set
mySet.has(5);    // false, 5 has been removed

mySet.size; // 4, we just removed one value
```

### Iterating Sets
```javascript
for (let item of mySet) console.log(item);
```


## References
* [Sets on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

## Related
* [WeakSet](weakset)
* [Map](map)
* [WeakMap](weakmap)
