[The Fetch API is not part of ES2015, but it is still relatively new, so I am including it here.]

`XMLHttpRequest` is slowly being superseded by the Fetch API. The Fetch API is Promise-based, which enables a cleaner, more concise syntax and avoids callback hell.  The Fetch API provides a `fetch()` method defined on the window object, which you can use to perform requests. This method returns a Promise that you can use to retrieve the response of the request.

## Syntax
The fetch method only has one mandatory argument, which is the URL of the resource you wish to fetch. A very basic example would look something like the following: 

```javascript
fetch('https://www.reddit.com/r/javascript/top/.json?limit=5')
.then(res => res.json())
.then(json => console.log(json));
```

* `fetch()` returns a Promise that returns a Response object when the Promise is fulfilled.
* The Response object has a `json()` method that returns the json when the Promise is fulfilled.


## References
* https://www.sitepoint.com/introduction-to-the-fetch-api/