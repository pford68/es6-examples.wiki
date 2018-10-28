## Contents
* [Description](#description)
* [Syntax](#syntax)
   * [Parameters](#parameters)
      * [The Request constructor](#the-request-constructor)
   * [`async`/`await`](#works-with-asyncawait)
   * [Setting the HTTP Method](#setting-the-http-method)
      * [POST requests](#post-requests)
   * [Setting Request Headers](#setting-request-headers)
   * [Reading Response Headers](#reading-response-headers)
* [Error Handling](#error-handling)
* [References](#references)
* [Related](#related)


## Description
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
* `json()` returns a promise because HTTP allows you to stream content to the client chunk by chunk, so even if the browser receives a response from the server, the content body might not all be there yet.
* Pass a Request object to `fetch()` to set the HTTP method or to set headers.
   * The Request and Response follow the HTTP specification closely.

### Parameters
* `fetch()` can take the URL string as the sole parameter for simple GET requests.
* Instead, `fetch()` can take a [Request object](#setting-the-http-method) to configure the request (e.g., setting the HTTP method).

#### The Request constructor 
* Usually takes a URL for the first parameter.
* Takes a simple object for setting request properties, as the second parameter.
* In addition, you can create a new request from an old one to tweak it for a different use case. For example, you can create a POST request from a GET request to the same resource. Here’s an example:
   ```javascript
   const postReq = new Request(request, { method: 'POST' });
   ```

### Works with `async/await`
```javascript
async function fetchTopFive(sub) {
  const URL = `https://www.reddit.com/r/${sub}/top/.json?limit=5`;
  const fetchResult = fetch(URL)
  const response = await fetchResult;
  const jsonData = await response.json();
  console.log(jsonData);
}

fetchTopFive('javascript');
```

* Above we make the request using `fetch()`.
* Then we use `await` to retrieve the JSON from the response.



### Setting the HTTP Method
To configure the request method, you can pass a `Request` object to the `fetch()` function. 

* The first argument to the Request constructor is the request URL
* The second argument is an option object that configures the request.
  * The "method" property contains the HTTP method.

#### Example
```javascript
async function fetchTopFive(sub) {
  const URL = `https://www.reddit.com/r/${sub}/top/.json?limit=5`;
  try {
    const fetchResult = fetch(
      new Request(URL, { method: 'GET', cache: 'reload' })
    );
    const response = await fetchResult;
    const jsonData = await response.json();
    console.log(jsonData);
  } catch(e){
    throw Error(e);
  }
}

fetchTopFive('javascript');
```


#### POST requests
* Pass a Request object to `fetch()`.
* Set the "method" option to `POST`.
* To post JSON, stringify it and pass it in the "body" option.

##### Example: creating a GitHub Gist
```javascript
function createGist(opts) {
  ChromeSamples.log('Posting request to GitHub API...');
  fetch('https://api.github.com/gists', {
    method: 'post',
    body: JSON.stringify(opts)
  }).then(function(response) {
    return response.json();
  }).then(function(data) {
    ChromeSamples.log('Created Gist:', data.html_url);
  });
}

function submitGist() {
  var content = document.querySelector('textarea').value;
  if (content) {
    createGist({
      description: 'Fetch API Post example',
      public: true,
      files: {
        'test.js': {
          content: content
        }
      }
    });
  } else {
    ChromeSamples.log('Please enter in content to POST to a new Gist.');
  }
}

var submitBtn = document.querySelector('button');
submitBtn.addEventListener('click', submitGist);
```


### Setting Request Headers
To set the request headers:
1. Create a Headers object, and call `append()` on it to add header key/value pairs.
1. Create a Request object, and add the Headers object to the "headers" option.
1. Pass the Request object to `fetch()`.

Here’s how to ask for JSON content only with the 'Accept' header:
```javascript
const headers = new Headers();
headers.append('Accept', 'application/json');
const request = new Request(URL, { method: 'GET', cache: 'reload', headers: headers });
```

### Reading Response Headers
You also can access the response headers. from the "headers" property of the Response object, but keep in mind that they’re read-only values.

```javascript
fetch(request).then(response => console.log(response.headers));
```


## Error Handling


## References
* https://www.sitepoint.com/introduction-to-the-fetch-api/
* https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
* https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
* https://googlechrome.github.io/samples/fetch-api/fetch-post.html


## Related
* [XmlHttpRequest Wrapper Libraries](https://www.sitepoint.com/comparison-javascript-http-libraries/)