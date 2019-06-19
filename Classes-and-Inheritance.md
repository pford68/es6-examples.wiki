## Contents
* [Classes](#classes)
  * [Class Declarations](#class-declarations)
    * [Hoisting](#hoisting)
  * [Class Expressions](#class-expressions)
* [Constructors](#constructors)
  * [Default Constructors](#default-constructors)
* [No Private Methods](#no-private-methods)
* [Static Methods](#static-methods)
* [Subclasses](#subclasses)
* [References](#references)
* [Notes](#notes)
* [Related](#related)

## Classes
**ES6 classes are a simple sugar** over the prototype-based OO pattern. Having a single convenient declarative form makes class patterns easier to use, and encourages interoperability. Classes support prototype-based inheritance, super calls, instance and static methods and constructors.

```javascript
class SkinnedMesh extends THREE.Mesh {
  constructor(geometry, materials) {
    super(geometry, materials);

    this.idMatrix = SkinnedMesh.defaultMatrix();
    this.bones = [];
    this.boneMatrices = [];
    //...
  }
  update(camera) {
    //...
    super.update();
  }
  get boneCount() {
    return this.bones.length;
  }
  set matrixType(matrixType) {
    this.idMatrix = SkinnedMesh[matrixType]();
  }
  static defaultMatrix() {
    return new THREE.Matrix4();
  }
}
```
### Class Declarations
The class declaration creates a new class with a given name using prototype-based inheritance.

Syntax:
```javascript
class name [extends] {
  // class body
}
```
* The class body of a class declaration is executed in strict mode. The constructor property is optional. 
* A default constructor is created if you do not provide one.
* Class declarations are not hoisted (unlike function declarations).
* You cannot re-declare an existing class.  
   * Attempting it will throw a TypeError.
   * This restriction applies only to class declarations, not to class expressions.

#### Hoisting
An important difference between function declarations and class declarations is that function declarations are hoisted and **class declarations are not**. You first need to declare your class and then access it, otherwise code like the following will throw a ReferenceError<sup>[1](#classes-declare-only-once)</sup>:

```javascript
var p = new Polygon(); // ReferenceError

class Polygon {}
```

In other words, you must declare a class before you can access it.

### Class Expressions
Similar to function expressions, class expressions **can be named or unnamed**. If named, the name of the class is local to the class body only. Again, JavaScript classes are using prototype-based inheritance.<sup>[2](#classes-prototype-based)</sup>

Syntax:
```javascript
var MyClass = class [className] [extends] {
  // class body
};
```

* With class expressions, you are able to omit the class name ("binding identifier"), which you can't with class statements. 
* Class expressions allow you to redefine/re-declare classes and don't throw any type errors like class declaration. 
* The constructor property is optional. 
* The `typeof` the **classes** generated using this keyword will always be "function".
   * The `typeof` for any instance of the class will be "object."
* As with class statements, the class body of class expressions is executed in strict mode.

This is just a simple anonymous class expression which you can refer to using the variable "Foo".

```javascript
var Foo = class {
  constructor() {}
  bar() {
    return "Hello World!";
  }
};

var instance = new Foo();
instance.bar(); // "Hello World!"
Foo.name; // "Foo"
```

### Named class expressions:
If you want to refer to the current class inside the class body, you can create a named class expression. This name is only visible in the scope of the class expression itself.

Example:
```javascript
var Foo = class NamedFoo {
  constructor() {}
  whoIsThere() {
    return NamedFoo.name;
  }
}
var bar = new Foo();
bar.whoIsThere(); // "NamedFoo"
NamedFoo.name; // ReferenceError: NamedFoo is not defined
Foo.name; // "NamedFoo"
```


## Constructors
The constructor method is a special method for creating and initializing an object created with a class.
* Constructors **cannot be overloaded**.
* A constructor can use the ``super`` keyword to call the constructor of a parent class.
   * ``super`` can be used only in constructors.
   * If ``super`` is used, it must be called before ``this`` is used.<sup>[3](#call-super-first)</sup>
* If you don't specify a constructor method, a default constructor is used.


### No overloading of constructors
There can only be one special method with the name "constructor" in a class. A SyntaxError will be thrown, if the class contains more than one occurrence of a constructor method.

### Syntax
```javascript
constructor([arguments]) { ... }
```

### Default constructors
If you don't specify a constructor method, a default constructor is used. 

For base classes, the default constructor is:

```javascript
constructor() {}
```

For derived classes, the default constructor is:

```javascript
constructor(...args) {
  super(...args);
}
````

## No `private` methods
As of March 2019, JavaScript classes still have no `private` methods.  The workarounds for this are the same as before classes<sup>[4](#private)</sup>.


## Static Methods
Declared with the ``static`` keyword.  Static methods are called without instantiating their class and are also not callable when the class is instantiated. Static methods are often used to create utility functions for an application.<sup>[5](#boxing)</sup>

Syntax:
```javascript
static methodName() { ... }
```

#### Calling static methods other static methods
In order to call a static method within another static method of the same class, **you can use** the ``this`` keyword.<sup>[6](#static-this)</sup>

```javascript
class StaticMethodCall {
  static staticMethod() {
    return 'Static method has been called';
  }
  static anotherStaticMethod() {
    return this.staticMethod() + ' from another static method';
  }
}
StaticMethodCall.staticMethod(); 
// 'Static method has been called'

StaticMethodCall.anotherStaticMethod(); 
// 'Static method has been called from another static method'
```

#### From class constructor and other methods
Static methods are not directly accessible using the this keyword from non-static methods. You need to call them using the class name: CLASSNAME.STATIC_METHOD_NAME() or by calling the method as a property of the constructor: this.constructor.STATIC_METHOD_NAME().

```javascript
class StaticMethodCall {
  constructor() {
    console.log(StaticMethodCall.staticMethod()); 
    // 'static method has been called.' 

    console.log(this.constructor.staticMethod()); 
    // 'static method has been called.' 
  }

  static staticMethod() {
    return 'static method has been called.';
  }
}
```

## Subclasses
### The ``extends`` keyword
```javascript
class ChildClass extends ParentClass { ... }
```
The extends keyword can be used to subclass custom classes as well as built-in objects.
The .prototype of the extension must be an Object or null.  

You can also extend ``null``, though I'm not sure why you would want to.


#### Example
```javascript
class Square extends Polygon {
  constructor(length) {
    // Here, it calls the parent class' constructor with lengths
    // provided for the Polygon's width and height
    super(length, length);
    // Note: In derived classes, super() must be called before you
    // can use 'this'. Leaving this out will cause a reference error.
    this.name = 'Square';
  }

  get area() {
    return this.height * this.width;
  }

  set area(value) {
    this.height = this.width = Math.sqrt(value);
    this.area = value;
  } 
}
```

#### Example (extending a built-in object)
```javascript
class myDate extends Date {
  constructor() {
    super();
  }

  getFormattedDate() {
    var months = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
    return this.getDate() + "-" + months[this.getMonth()] + "-" + this.getFullYear();
  }
}
```

## References
* https://github.com/lukehoban/es6features#classes
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/class

## Notes
1. <a name="classes-declare-only-once"></a>https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
1. <a name="call-super-first"></a>https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/class
1. <a name="classes-prototype-based"></a>https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/class
1. <a name="private"></a>[ES5 to ESNext — here’s every feature added to JavaScript since 2015](https://tinyurl.com/y4fszh3s)
   > JavaScript does not have a built-in way to define private or protected methods.
1. <a name="boxing"></a>Boxing with prototype and static methods

    When a static or prototype method is not called through an object or is called with "this" as Boolean, string, number, undefined or null, then the ``this`` value would be undefined inside the called function. Autoboxing will not occur. The behaviour will be same even if we write the code in non strict mode.

   ```javascript
   class Animal { 
     speak() {
       return this;
     }
     static eat() {
       return this;
     }
   }

   let obj = new Animal();
   let speak = obj.speak;
   speak(); // undefined...unlike with a prototype assignment

   let eat = Animal.eat;
   eat(); // undefined...expected because eat is static, but it would happen here anyway.
   ```
1. <a name="static-this"></a>https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/static

## Related
* [Modules](modules)
