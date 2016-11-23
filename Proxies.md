In computing terms, a proxy sits between you and the thing you are communicating with. The term is most often applied to a proxy server — a device between the web browser (Chrome, Firefox, Safari, Edge etc.) and the web server (Apache, NGINX, IIS etc.) where a page is located. The proxy server can modify requests and responses. For example, it can increase efficiency by caching regularly-accessed assets and serving them to multiple users.

Similarly, ES6 proxies sit between your code and an object. A proxy allows you to perform meta-programming operations such as intercepting a call to inspect or change an object’s property.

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


## References
* [ES6 Proxies (SitePoint)](https://www.sitepoint.com/preparing-ecmascript-6-proxies/)