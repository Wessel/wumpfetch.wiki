## Starting off with wumpfetch

### `wumpfetch(url: string | object, method?: string | object): WumpRequest`
  * `{string|object} url` - Either the URL to post to or an object containing all [request options](./Options.md)
  * `{string|object} method` - Either the method to use for the request or an object containing all [request options](./Options.md).

You can createa  request by [Chaining](./Chaining..md) methods or by passing an [Object](./Options.md) with all the request options you want.

```js
const wumpfetch = require('wumpfetch'); // Declare wumpfetch
const req = await wumpfetch('https://postboi.com/wumpJson', { chaining: false }); // Create a request with chaining disabled to automatically send it to `https://postboi.com/wumpJson`
console.log(req.parse()); // => { package: 'wumpfetch' }
```

### Globally setting the `User-Agent`
You can also set the default `User-Agent` header with wumpfetch, so that you don't have to pass the `User-Agent` header for each request, you can set it as followed.

`wumpfetch.userAgent = 'Project/version (repository)';`

### Methods
Wumpfetch makes custom functions for the most common methods, but you can pass any method you want inside of the [request options](./Options.md) or as the second parameter inside of the initial request.
The most common supported methods are: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `CONNECT`, `OPTIONS`, `TRACE` and `PATCH`.