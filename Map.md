Objects are similar to Maps in that both let you set keys to values, retrieve those values, delete keys, and detect whether something is stored at a key. Because of this (and because there were no built-in alternatives), Objects have been used as Maps historically; however, there are important differences between Objects and Maps that make using a Map better.

## Syntax

```javascript
new Map([iterable])
```
* The Map constructor takes an optional iterable object[1](#iterable-def) as input.
* The constructor **can** have zero parameters.
* The kind of array that will work as input is a two-dimensional array of key-value pairs, where each element is an array with a key and value for the two elements:

   ```javascript
   var array = [['key1', 'value1'], ['key2', 100]];
   var map = new Map(array);
   ```

## Differences between Maps and Objects
* An Object has a prototype, so there are default keys in the map. This could be bypassed by using map = Object.create(null) since ES5, but was seldom done.
* The keys of an Object are Strings and Symbols, whereas they can be any value for a Map, including functions, objects, and or any primitive.
* You can get the size of a Map easily with the size property, while the size of an Object must be determined manually. 

## When to Use Maps over Objects.
Objects should still be used in most cases. Map instances are only useful for collections, and you should consider adapting your code where you have previously used objects for such. Objects should be used as records, with fields and methods.

If you're still not sure which one to use, ask yourself the following questions:
* Are keys usually unknown until run time, do you need to look them up dynamically?
* Do all values have the same type, and can be used interchangeably?
* Do you need keys that aren't strings?
* Are key-value pairs often added or removed?
* Do you have an arbitrary (easily changing) amount of key-value pairs?
* Is the collection iterated?

Those all are signs that you want a Map for a collection. If in contrast you have a fixed amount of keys, operate on them individually, and distinguish between their usage, then you want an object.

## Methods and Properties
See [Maps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map).

* ``size``
   * instance property
   * holds the number of elements in the Map
* ``get(key)``
* ``set(key, value)``
* ``delete(key)``
* ``has(key)``
  * Returns true/false for whether an element with the given key exists or not. 
* ``clear()``
* ``forEach(callback[, thisArg])``
   * Callback params
      * value: the value of the element processed
      * key: the key of the element processed
      * map: the Map object being processed
* ``entries()``
* ``keys()``
   * Returns a new Iterator object that contains the values for each element in the Map object in insertion order.
* ``values()``
   * Returns a new Iterator object that contains the keys for each element in the Map object in insertion order.

## Examples
```javascript
var myMap = new Map();

var keyString = "a string",
    keyObj = {},
    keyFunc = function () {};

// setting the values
myMap.set(keyString, "value associated with 'a string'");
myMap.set(keyObj, "value associated with keyObj");
myMap.set(keyFunc, "value associated with keyFunc");

myMap.size; // 3

// getting the values
myMap.get(keyString);    // "value associated with 'a string'"
myMap.get(keyObj);       // "value associated with keyObj"
myMap.get(keyFunc);      // "value associated with keyFunc"

myMap.get("a string");   // "value associated with 'a string'"
                         // because keyString === 'a string'
myMap.get({});           // undefined, because keyObj !== {}
myMap.get(function() {}) // undefined, because keyFunc !== function () {}
```

## Iterating Maps
Maps can be iterated using the ``forEach()`` method:

```javascript
myMap.forEach(function(value, key) {
  console.log(key + " = " + value);
});
// Will show 2 logs; first with "0 = zero" and second with "1 = one"
```

## References
* [Maps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)

## Notes
1. <a name="iterable-def"></a> Iterable

   >Iterable is an Array or other iterable object whose elements are key-value pairs (2-element Arrays).

## Related
* [WeakMap](weakmap)
* [Set](set)
* [WeakSet](weakset)

