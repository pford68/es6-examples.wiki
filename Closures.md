``let`` (block-scoping) appears to have no impact on the behavior of closures.

```javascript

// Using var for internal variables
let a = (function(){

    var i = 3;

    return {
        getState: function(){
            return i;
        },
        setState: function(value){
            i = value;
        }
    }
})();

// Using ``let`` for internal variables
let b = (function(){

    let i = 10;

    return {
        getState: function(){
            return i;
        },
        setState: function(value){
            i = value;
        }
    }
})();

console.log('a.getState()', a.getState());  // Prints 3, as expected. 
console.log('b.getState()', b.getState());  // Prints 10, as expected.
b.setState(41);
console.log('b.getState()', b.getState());  // Prints 41, as expected.
```