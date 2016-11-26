## Contents
* [Map](#map)
* [Set](#set)
* [WeakMap](#weakmap)
   * [Why?](#why-weakmap)
* [WeakSet](#weakset)

## Map
Objects are similar to Maps in that both let you set keys to values, retrieve those values, delete keys, and detect whether something is stored at a key. Because of this (and because there were no built-in alternatives), Objects have been used as Maps historically; however, there are important differences between Objects and Maps that make using a Map better.

### Map Syntax

```javascript
new Map([iterable])
```
* The Map constructor takes an iterable object[1](#iterable-def) as input.
* The constructor **can** have zero parameters.

### Differences between Maps and Objects
* An Object has a prototype, so there are default keys in the map. This could be bypassed by using map = Object.create(null) since ES5, but was seldom done.
* The keys of an Object are Strings and Symbols, whereas they can be any value for a Map, including functions, objects, and or any primitive.
* You can get the size of a Map easily with the size property, while the size of an Object must be determined manually. 

### When to Use Maps over Objects.
This does not mean you should use Maps everywhere, objects still are used in most cases. Map instances are only useful for collections, and you should consider adapting your code where you have previously used objects for such. Objects should be used as records, with fields and methods.

If you're still not sure which one to use, ask yourself the following questions:
* Are keys usually unknown until run time, do you need to look them up dynamically?
* Do all values have the same type, and can be used interchangeably?
* Do you need keys that aren't strings?
* Are key-value pairs often added or removed?
* Do you have an arbitrary (easily changing) amount of key-value pairs?
* Is the collection iterated?

Those all are signs that you want a Map for a collection. If in contrast you have a fixed amount of keys, operate on them individually, and distinguish between their usage, then you want an object.

### Map Methods and Properties
See [Maps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map).

### Map Examples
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

### Iterating Maps
Maps can be iterated using the ``forEach()`` method:

```javascript
myMap.forEach(function(value, key) {
  console.log(key + " = " + value);
});
// Will show 2 logs; first with "0 = zero" and second with "1 = one"
```

## Set
The Set is a collection of unique values.  
* They can be of any type, whether primitive values or object references.
* You can iterate through the elements of a set in insertion order. 
* A value in the Set may only occur once; it is unique in the Set's collection.

### Set Syntax
```javascript
new Set([iterable]);
```
* The Set constructor takes an Iterable object as input.
* The constructor **can** have zero parameters.
* If an iterable object is passed, all of its elements will be added to the new Set. null is treated as undefined.

### Set Methods/Propertes
* See [Sets on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set).

### Set Example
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

## WeakMap
The WeakMap object is a collection of key/value pairs in which the keys are weakly referenced.  
* The keys must be objects and the values can be arbitrary values.
* Keys cannot be primitive values or Symbols.
* Because of references being weak, **WeakMap keys are not enumerable** (i.e. there is no method giving you a list of the keys). 
  * If they were, the list would depend on the state of garbage collection, introducing non-determinism. 
  * If you want to have a list of keys, you should use a Map.

### WeakMap Syntax
```javascript
new WeakMap([iterable])
```
* The constructor takes an iterable object as input.
* The constructor **can** have zero parameters.

### Why WeakMap?
The same API could be implemented in JavaScript with two arrays (one for keys, one for values) shared by the four API methods. Such an implementation would have two main inconveniences. The first one is an O(n) search (n being the number of keys in the map). The second one is a memory leak issue. With manually written maps, the array of keys would keep references to key objects, preventing them from being garbage collected. 

In native WeakMaps, references to key objects are held "weakly", which means that they do not prevent garbage collection in case there would be no other reference to the object.  

* WeakMaps provide a way to extend objects from the outside without interfering with garbage collection.[2](#more-why-weakmap)
  * Whenever you want to extend an object but can't because it is sealed - or from an external source - a WeakMap can be applied.
  * A WeakMap is a map (dictionary) where the keys are weak - that is, if all references to the key are lost and there are no more references to the value - the value can be garbage collected. 

### Use cases
Some use cases that would otherwise cause a memory leak and are enabled by WeakMaps include:[3](more-why-weakmap2)
* Keeping private data about a specific object and only giving access to it to people with a reference to the Map. * A more ad-hoc approach is coming with the private-symbols proposal but that's a long time from now.
* Keeping data about library objects without changing them or incurring overhead.
* Keeping data about a small set of objects where many objects of the type exists to not incur problems with hidden classes JS engines use for objects of the same type.
* Keeping data about host objects like DOM nodes in the browser.
* Adding a capability to an object from the outside (like the event emitter example in the other answer).

### WeakMap Methods/Properties
* See [WeakMaps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap).

## WeakSet

## References
* [Maps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)

## Notes
1. <a name="iterable-def"></a> Iterable

   >Iterable is an Array or other iterable object whose elements are key-value pairs (2-element Arrays).
1. <a name="more-why-weakmap"></a> http://stackoverflow.com/questions/29413222/what-are-the-actual-uses-of-es6-weakmap
1. <a name="more-why-weakmap2"></a> IBid