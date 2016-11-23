In computing terms, a proxy sits between you and the thing you are communicating with. The term is most often applied to a proxy server — a device between the web browser (Chrome, Firefox, Safari, Edge etc.) and the web server (Apache, NGINX, IIS etc.) where a page is located. The proxy server can modify requests and responses. For example, it can increase efficiency by caching regularly-accessed assets and serving them to multiple users.

Similarly, ES6 proxies sit between your code and an object. A proxy allows you to perform meta-programming operations such as intercepting a call to inspect or change an object’s property.


### Support
* Chrome 49.0+
* Firefox 18.0+
* Edge 13
* Opera 36
* Safari 10.0
* Explorer lol!!!!!

### Babel
Proxies cannot be compiled into ES5 code because there is no ES5 equivalent.  You need a polyfill for browsers that don't support them.

### Terminology for ES6 Proxies
|Term|Definition|
|:---|:---|
|target|The original object the proxy will virtualize. This could be a JavaScript object such as the jQuery library or native objects such as arrays or even another proxies.|
|handler|An object which implements the proxy’s behavior using "traps." It will intercept all operations on the target. It is **not** the proxy itself, but the |
|traps|Functions defined in the handler which provide access to the target when specific properties or methods are called.|

### Example

```javascript

var target = {
  a: 1,
  b: 2,
  c: 3
};


var handler = {

  // Trap
  get: function(target, name) {
    return (
      name in target ? target[name] : 42
    );
  }

};
```


## Full Example (Two-Way Data-Binding)
```javascript

// The target:  internal state for #inputname field
var myUser = {
  id: 'inputname',
  name: ''
};

// Input handler for the input field
inputChange(myUser);
// bind input to object
function inputChange(myObject) {

	if (!myObject || !myObject.id) return;

	var input = document.getElementById(myObject.id);
	input.addEventListener('onchange', function(e) {
		myObject.name = input.value;
	});
}




// proxy handler
var inputHandler = {

  set: function(target, prop, newValue) {

    if (prop == 'name' && target.id) {

      // update object property
      target[prop] = newValue;

      // update input field value
      document.getElementById(target.id).value = newValue;

      return true;
    }
    else return false;

  }

}

// create proxy
var myUserProxy = new Proxy(myUser, inputHandler);

// set a new name
myUserProxy.name = 'Craig';
console.log(myUserProxy.name); // Craig
console.log(document.getElementById('inputname').value); // Craig
```

## References
* [ES6 Proxies (SitePoint)](https://www.sitepoint.com/preparing-ecmascript-6-proxies/)