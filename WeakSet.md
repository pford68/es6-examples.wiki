WeakSet is the weak counterpart to the Set data type. 

* A WeakSet only accepts objects as its values. 
   * This means that {}, function(){} (functions inherit from Object), and instances of your own classes are allowed
   * But "test", 1, and other primitive data types are not.
* WeakSet objects don’t prevent garbage collection if there aren’t any other references to an object stored (the reference is weak). 
   * Thus, there aren’t any methods to retrieve values or more than one element at once such as Set.prototype.values() and Set.prototype.entries().
   * Thus, like WeakMap, WeakSet has no ``size`` property.

## References
* https://www.sitepoint.com/preparing-ecmascript-6-set-weakset/

## Related
* [Map](map)
* [WeakMap](weakmap)
* [Set](set)