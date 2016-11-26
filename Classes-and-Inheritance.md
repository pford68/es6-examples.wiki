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

## Static members
Declared with the ``static`` keyword.

## Subclasses
### The ``extends`` keyword
```javascript
class ChildClass extends ParentClass { ... }
```
The extends keyword can be used to subclass custom classes as well as built-in objects.
The .prototype of the extension must be an Object or null.

## References
* https://github.com/lukehoban/es6features#classes
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends