## ``for...of``
The ``for...of`` statement creates a loop iterating over iterable objects (including Array, Map, Set, String, TypedArray, arguments object and so on), invoking a custom iteration hook with statements to be executed for the value of each distinct property.

### Syntax
```javascript
for (variable of iterable) {
  statement
}
```

### Examples
* [Arrays](#iterating-over-an-array)
* [Strings](#iterating-over-a-string)
* [Maps](#iterating-over-a-map)
* [Sets](#iterating-over-a-set)
* [DOM Collection](#iterating-over-a-dom-collection)
* [Iterable Objects](#iterating-over-an-iterable-object)


#### Iterating over An Array
```javascript
let iterable = [10, 20, 30];

for (let value of iterable) {
  console.log(value);
}
// 10
// 20
// 30
```

#### Iterating over a String

```javascript
let iterable = "boo";

for (let value of iterable) {
  console.log(value);
}
// "b"
// "o"
// "o"
```

#### Iterating over a Map

```javascript
let iterable = new Map([["a", 1], ["b", 2], ["c", 3]]);

for (let entry of iterable) {
  console.log(entry);
}
// [a, 1]
// [b, 2]
// [c, 3]

for (let [key, value] of iterable) {
  console.log(value);
}
// 1
// 2
// 3
```

#### Iterating over a Set

```javascript
let iterable = new Set([1, 1, 2, 2, 3, 3]);

for (let value of iterable) {
  console.log(value);
}
// 1
// 2
// 3
```

#### Iterating over a DOM collection

Iterating over DOM collections like NodeList: the following example adds a read class to paragraphs that are direct descendants of an article:

```javascript
// Note: This will only work in platforms that have
// implemented NodeList.prototype[Symbol.iterator]
let articleParagraphs = document.querySelectorAll("article > p");

for (let paragraph of articleParagraphs) {
  paragraph.classList.add("read");
}
```

#### Iterating over other iterable objects
You can also iterate over an object that explicitly implements iterable protocol:

```javascript
var iterable = {
  [Symbol.iterator]() {
    return {
      i: 0,
      next() {
        if (this.i < 3) {
          return { value: this.i++, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

for (var value of iterable) {
  console.log(value);
}
// 0
// 1
// 2
```

### Difference between ``for...of`` and ``for...in``
In short, ``for...of`` is only for collections, not objects, unless the latter has a Symbol.iterator.
* The ``for...in`` loop will iterate over all enumerable properties of an **object**.
* The ``for...of`` syntax is specific to **collections**, rather than all objects. It will iterate in this manner over the elements of any collection that has a [Symbol.iterator] property.

Example of the differences:

```javascript
Object.prototype.objCustom = function () {}; 
Array.prototype.arrCustom = function () {};

let iterable = [3, 5, 7];
iterable.foo = "hello";

for (let i in iterable) {
  console.log(i); // logs 0, 1, 2, "foo", "arrCustom", "objCustom"
}

for (let i of iterable) {
  console.log(i); // logs 3, 5, 7
}
```


## References
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of
