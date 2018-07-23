The symbol is a new primitive type, a unique token that is guaranteed never to clash with another symbol. In this sense, you could think of them as a kind of UUID (Universally Unique Identifier).

## Usage
Creating new symbols is very straightforward and is simply a case of calling the Symbol function. Note that this is a just a standard function and not an object constructor. Trying to call it with the new operator will result in a TypeError.

```javascript
let foo = Symbol();
let bar = Symbol();

foo === bar
// <-- false
```

Symbols can also be created with a label, by passing a string as the first argument. The label does not affect the value of the symbol, but is useful for debugging, and is shown if the symbol’s toString() method is called. It’s possible to create multiple symbols with the same label, but there’s no advantage to doing so and this would probably just lead to confusion.

```javascript
let foo = Symbol('baz');
let bar = Symbol('baz');

foo === bar
// <-- false
console.log(foo);
// <-- Symbol(baz)
```

## Potential Uses
### Alternatives to constants

### Unique Keys
Using the bracket notation, we can also use symbols as property keys. 

Advantages:

1. You can be sure that symbol-based keys will never clash, unlike string keys, which might conflict with keys for existing properties or methods of an object. 
1. They won’t be enumerated in ``for..in`` loops, and are ignored by functions such as ``Object.keys()``, ``Object.getOwnPropertyNames()`` and ``JSON.stringify()``. 
  * This makes them ideal for properties that you don’t want to be included when serializing an object.

```javascript
let user = {};
let email = Symbol();

user.name = 'Fred';
user.age = 30;
user[email] = 'fred@example.com';

Object.keys(user);
// <-- Array [ "name", "age" ]

Object.getOwnPropertyNames(user);
// <-- Array [ "name", "age" ]

JSON.stringify(user);
// <-- "{"name":"Fred","age":30}"
```


## References
* https://www.sitepoint.com/preparing-ecmascript-6-symbols-uses/
* https://www.sitepoint.com/es6-symbols-uses/