The WeakMap object is a collection of key/value pairs in which the keys are weakly referenced.  
* The keys must be objects and the values can be arbitrary values.
* Keys cannot be primitive values or Symbols.
* Because of references being weak, **WeakMap keys are not enumerable** (i.e. there is no method giving you a list of the keys). 
  * If they were, the list would depend on the state of garbage collection, introducing non-determinism. 
  * If you want to have a list of keys, you should use a Map.
* **In a weak map you can store the data based on a key and when the key gets garbage collected so do the values.**[1](#more-why-weakmap)

In short, a WeakMap is a more memory-safe Map, because values are garbage-collected when their keys are deleted (unless there are other references to those values outside the Map).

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
* Consequently, there is no ``size`` property available.


## Why WeakMap?
The same API could be implemented in JavaScript with two arrays (one for keys, one for values) shared by the four API methods. Such an implementation would have two main inconveniences. The first one is an O(n) search (n being the number of keys in the map). The second one is a memory leak issue. With manually written maps, the array of keys would keep references to key objects, preventing them from being garbage collected. 

In native WeakMaps, references to key objects are held "weakly", which means that they do not prevent garbage collection in case there would be no other reference to the object.  

* WeakMaps provide a way to extend objects from the outside without interfering with garbage collection.[2](#more-why-weakmap2)
  * Whenever you want to extend an object but can't because it is sealed - or from an external source - a WeakMap can be applied.
* A WeakMap is a map (dictionary) where the keys are weak - that is, if all references to the key are lost and there are no more references to the value - the value can be garbage collected. 

### Example
Let's say I'm using an API that gives me a certain object:

```javascript
var obj = getObjectFromLibrary();
```

Now, I have a method that uses the object:

```javascript
function useObj(obj){
   doSomethingWith(obj);
}
```

I want to keep track of how many times the method was called with a certain object and report if it happens more than N times. Naively one would think to use a Map:

```javascript
var map = new Map(); // maps can have object keys
function useObj(obj){
    doSomethingWith(obj);
    var called = map.get(obj) || 0;
    called++; // called one more time
    if(called > 10) report(); // Report called more than 10 times
    map.set(obj, called);
}
```

This works, but it has a memory leak - we now keep track of every single library object passed to the function which keeps the library objects from ever being garbage collected. Instead - we can use a WeakMap:

```javascript
var map = new WeakMap(); // create a weak map
function useObj(obj){
    doSomethingWith(obj);
    var called = map.get(obj) || 0;
    called++; // called one more time
    if(called > 10) report(); // Report called more than 10 times
    map.set(obj, called);
}
```

And the memory leak is gone.[4](#memeory-leak-explanation)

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
* https://www.sitepoint.com/preparing-ecmascript-6-map-weakmap/

## Notes
1. <a name="more-why-weakmap"></a> http://stackoverflow.com/questions/29413222/what-are-the-actual-uses-of-es6-weakmap
1. <a name="more-why-weakmap2"></a> Ibid
1. <a name="more-why-weakmap3"></a> Ibid
1. <a name="memory-leak-explanation"></a>In this example, the memory leak stems from the fact that "obj" is never removed from the Map.  According to the author of the [example](http://stackoverflow.com/questions/29413222/what-are-the-actual-uses-of-es6-weakmap), this is because we would not know when to remove it, in this scenario.

    > @ltamajs4 sure, in the useObj example using a Map and not a WeakMap we use the passed in object as a map key. The object is never removed from the map (since we wouldn't know when to do that) so there is always a reference to it and it can never be garbage collected. In the WeakMap example as soon as all other references to the object are gone - the object can be cleared from the WeakMap. If you're still not sure what I mean please let me know – Benjamin Gruenbaum Oct 28 at 13:56
    * I'm not sure that latter point, not knowing when to remove "obj," is correct.  It seems like we could remove it before we re-set.

## Related
* [Map](map)
* [Set](set)
* [WeakSet](weakset)