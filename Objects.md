We could already create getters/setters for objects with ``Object.defineProperty()``.  Now we can add them at the time that we create the object, as in creating an object literal:

```javascript
var log = ['test'];
var obj = {
  get latest () {
    if (log.length == 0) return undefined;
    return log[log.length - 1]
  }
}
console.log (obj.latest); // Will return "test".
```



## Getters
* Can have an identifier which is either a number or a string
* Must have exactly **zero** parameters.
* You cannot have more than one getter for the same property in the same object:  no overloading getters.
* You cannot both declare a property and have getters/setters for that property:  getters/setters create dynamic properties.
* Can be removed using the delete operator:  ``delete obj.latest``
* Starting with ECMAScript 6, you can also use expressions for a computed property name to bind to the given function.

Syntax:
```javascript
{get prop() { ... } }  // "prop" is the name of the property to bind to the function
{get [expression]() { ... } }
```

### Lazy Initialization and Caching
Getters do not calculate the property's value until it is accessed. A getter defers the cost of calculating the value until the value is needed, so can provide lazy initialization. 

An additional optimization technique to lazify or delay the calculation of a property value and cache it for later access are smart or memoized getters. The value is calculated the first time the getter is called, and is then cached so subsequent accesses return the cached value without recalculating it. This is useful in the following situations:

* If the calculation of a property value is expensive (takes much RAM or CPU time, spawns worker thread, retrieves remote file, etc).
* If the value isn't needed just now. It will be used later, or in some case it's not used at all.
* If it's used, it will be accessed several times, and there is no need to re-calculate that value will never be changed, or shouldn't be re-calculated.
* This means that you shouldn't use a lazy getter for a property whose value you expect to change, because the getter will not recalculate the value.

## Setters
```javascript
var o = {
  set current (str) {
    this.log[this.log.length] = str;
  },
  log: []
}
```

The ``set`` syntax binds an object property to a function to be called when there is an attempt to set that property. In JavaScript, a setter can be used to execute a function whenever a specified property is attempted to be changed. Setters are most often used in conjunction with getters to create a type of pseudo-property. It is not possible to simultaneously have a setter on a property that holds an actual value.

Note the following when working with the set syntax:
* It can have an identifier which is either a number or a string;
* It must have **exactly one parameter**.
* Cannot be used for properties that have been explicitly declared:  again, getters/setters create dynamic properties.
* A setter can be removed using the delete operator:  ``delete o.current``.

Syntax:
```javascript
{set prop(val) { . . . }}
{set [expression](val) { . . . }}
```


## References
* [ES6 Setters on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set)
* [ES6 Getters on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)
