The symbol is a new primitive type, a unique token that is guaranteed never to clash with another symbol. In this sense, you could think of them as a kind of UUID (Universally Unique Identifier).

## Usage
Creating new symbols is very straightforward and is simply a case of calling the Symbol function. Note that this is a just a standard function and not an object constructor. Trying to call it with the new operator will result in a TypeError.

```javascript
let foo = Symbol();
let bar = Symbol();

foo === bar
// <-- false
```


## References
* https://www.sitepoint.com/preparing-ecmascript-6-symbols-uses/