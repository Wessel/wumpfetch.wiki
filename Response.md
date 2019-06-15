## Response that's returned from `WumpRequest`
Whenever you finish off your request by sending it, the server will (after some time) always give a response, and that'll be returned as the `response`.

### WumpResponse

```js
{
  'body': any,
  'coreRes': object,
  'headers': object,
  'statusCode': number
}
```

### `WumpResponse.parse(): string | object | buffer`
Parse the incoming `body` from the server.

```js
const req = await wumpfetch('https://postboi.com/wumpJson').send(); // Create the GET request (asynchronously) and send it
const res = req.parse(); // => { package: 'wumpfetch' }
```

### `WumpResponse.json(): object`
Parse the incoming `body` from the server as an `Object`.

```js
const req = await wumpfetch('https://postboi.com/wumpJson').send(); // Create the GET request (asynchronously) and send it
const res = req.json(); // => { package: 'wumpfetch' }
```

### `WumpResponse.text(): string`
Parse the incoming `body` from the server as a `String`.

```js
const req = await wumpfetch('https://postboi.com/wumpText').send(); // Create the GET request (asynchronously) and send it
const res = req.text(); // => 'Wumpfetch!'
```

### `WumpResponse.buffer(): buffer`
Parse the incoming `body` from the server as a `Buffer`.

```js
const req = await wumpfetch('https://postboi.com/wumpText').send(); // Create the GET request (asynchronously) and send it
const res = req.buffer(); // => <Buffer 77 75 6d 70 66 65 74 63 68 21>
```