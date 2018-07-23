## New methods
### `Array.from(array-like[, mapFn, $this])`
Creates a new Array instance from an array-like or an iterable object, like the `arguments` object or a NodeList. 


### `Array.prototype.find(callback[, $this])`
Returns the first value in the array that satisfies the provided callback function, or `undefined` otherwise. 

* The callback is executed once for each element in the array until it finds one where a truthy value is returned. 
* If there’s more than one element in the array, that will return a truthy value, and only the first is returned.
* Accepts a callback function used to test the elements of the array and an optional argument to set the context (this value) of the callback function. 

The callback function receives three parameters:
1. element: the current element
1. index: the index of the current element
1. array: the array you used to invoke the method.


### `Array.prototype.findIndex(callback[, $this])`
Like Array.prototype.find(), but returns the index of the first element that returns true from the callback.


### `Array.prototype.fill(value[, start, end])`
Fills an array with a specified value optionally from a start index to an end index (not included).
* The default values for start and end are respectively 0 and the length of the array. 
* These parameters can also be negative. If start or end are negative, the positions are calculated starting from the end of the array.

## References
* https://www.sitepoint.com/es6-array-methods-array-prototype/