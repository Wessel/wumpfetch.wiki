## Chaining functions in Wumpfetch
You can also chain functions in Wumpfetch to change the request data, instead of passing an object inside of the initial call.

### `WumpRequest.query(name: string | object, value?: string): WumpRequest`
  * `{string|object} name` - Either the name of the query or an object containing multiple queries
  * `{string} value` - The value of the query if the type of `name` equals to `string`

You can append a query to the base URL (`BASE_URL?name=value`).

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .query('q', 'wumpfetch') // add the query `q` with value `wumpfetch`
  .query({
    'utf8': '✓', // Add the query `utf8` with value `✓` 
    'type': 'Repositories' // Add the query `type` with value `Repositories`
  })
  .send(); // Send the request
```

### `WumpRequest.body(data: any, sendAs?: string): WumpRequest`
  * `{any} data` - The body to send with the request
  * `{string} sendAs` - The way to send the body as

Send a body to the URL whenever you finish your request.

```js
await wumpfetch('https://httpbin.org/', 'POST') // Create the POST request (asynchronously)
  .body({ 'cute': 'cats' }) // add a JSON formatted body, wumpfetch automatically sets `sendAs` as object if an object is passed
  .send(); // Send the request
```

### `WumpRequest.header(name: string | object, value?: string): WumpRequest`
  * `{string|object} name` - Either the name of the header or an object containing multiple headers
  * `{string} value` - The header's contents if the type of `name` equals to `string`

Add a header to your request.

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .header('User-Agent', 'wumpfetch') // add the header `User-Agent` with value `wumpfetch`
  .header({
    'Authorization': 'Super secret token', // Add the header `Authorization` with value `Super secret token` 
    'Content-Type': 'application/json' // Add the header `Content-Type` with value `application/json`
  })
  .send(); // Send the request
```

### `WumpRequest.compress(): WumpRequest`
Accept compression from the server (`gzip`, `deflate`)

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .compress() // Accept compression from the server
  .send(); // Send the request
```

### `WumpRequest.path(p: string): WumpRequest`
  * `{string} p` - The updated path

Change the path that the request should be changed to

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .path('/yeet') // Change the URL to `https://httpbin.org/yeet`
  .send(); // Send the request
```

### `WumpRequest.stream(): WumpRequest`
Accept a stream from the server

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .stream() // Accept a stream from the server
  .send(); // Send the request
```

### `WumpRequest.option(name: string, value: string): WumpRequest`
Change an option from [HTTP(S)'s](https://nodejs.org/api/http.html#http_http_request_options_callback) core options

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .option('auth', 'poster:SecretPassword') // Set the core option `auth` to `poster:SecretPassword`
  .send(); // Send the request
```

### `WumpRequest.timeout(timeout: number): WumpRequest`
Set the request timeout in milliseconds (ms)

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .timeout(10000) // Set the timeout to 10000ms (10s)
  .send(); // Send the request
```

### `Wumprequest.send(): WumpResponse`
Finish off the request by sending it to the server

```js
await wumpfetch('https://httpbin.org/') // Create the GET request (asynchronously)
  .send(); // Send the request
```