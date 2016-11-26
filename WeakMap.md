The WeakMap object is a collection of key/value pairs in which the keys are weakly referenced.  
* The keys must be objects and the values can be arbitrary values.
* Keys cannot be primitive values or Symbols.
* Because of references being weak, **WeakMap keys are not enumerable** (i.e. there is no method giving you a list of the keys). 
  * If they were, the list would depend on the state of garbage collection, introducing non-determinism. 
  * If you want to have a list of keys, you should use a Map.

## Syntax
```javascript
new WeakMap([iterable])
```
* The constructor takes an iterable object as input.
* The constructor **can** have zero parameters.

## Differences from Map
* WeakMap only accepts objects as keys. 
   * This means that {}, function(){} (remember that functions inherit from Object), and instances of your own classes are allowed, 
   * But 'key', 10, and other primitive data types are not.
* WeakMap objects don’t prevent garbage collection if there aren’t any other references to an object which is acting as a key (the reference is weak). 
   * Due to this difference, there is no method to retrieve keys (for example the Map.prototype.keys() method for Map) or more than one element at once (like Map.prototype.values() and Map.prototype.entries()).  See [Why WeakMap](#why-weakmap) for more information.

It’s also worth noting that Chrome 37 and Opera 24 (the latest stables at the time of writing) support WeakMap and its methods without a flag, while the same isn’t true for Map.

## Why WeakMap?
The same API could be implemented in JavaScript with two arrays (one for keys, one for values) shared by the four API methods. Such an implementation would have two main inconveniences. The first one is an O(n) search (n being the number of keys in the map). The second one is a memory leak issue. With manually written maps, the array of keys would keep references to key objects, preventing them from being garbage collected. 

In native WeakMaps, references to key objects are held "weakly", which means that they do not prevent garbage collection in case there would be no other reference to the object.  

* WeakMaps provide a way to extend objects from the outside without interfering with garbage collection.[2](#more-why-weakmap)
  * Whenever you want to extend an object but can't because it is sealed - or from an external source - a WeakMap can be applied.
  * A WeakMap is a map (dictionary) where the keys are weak - that is, if all references to the key are lost and there are no more references to the value - the value can be garbage collected. 

## Use cases
Some use cases that would otherwise cause a memory leak and are enabled by WeakMaps include:[3](more-why-weakmap2)
* Keeping private data about a specific object and only giving access to it to people with a reference to the Map. 
* Keeping data about library objects without changing them or incurring overhead.
* Keeping data about a small set of objects where many objects of the type exists to not incur problems with hidden classes JS engines use for objects of the same type.
* Keeping data about host objects like DOM nodes in the browser.
* Adding a capability to an object from the outside (like the event emitter example in the other answer).

## Methods/Properties
* See [WeakMaps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap).

## References
* [WeakMaps on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
* http://stackoverflow.com/questions/29413222/what-are-the-actual-uses-of-es6-weakmap

## Notes
1. <a name="more-why-weakmap"></a> http://stackoverflow.com/questions/29413222/what-are-the-actual-uses-of-es6-weakmap
1. <a name="more-why-weakmap2"></a> Ibid