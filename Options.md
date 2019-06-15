## Using objects inside of requests
You can, instead of chain methods also pass one big object inside of the initial request.

### `WumpOptions`
```js
{
  'url': string || URL,
  'parse': string,
  'chain': boolean,
  'method': string,
  'headers': object,
  'timeout': number,
  'streamed': boolean,
  'sendDataAs': string,
  'compressed': boolean,
  'coreOptions': object
  'followRedirects': boolean
  'body' || 'data' || 'form' || 'json': any,
}
```

### Methods
You can pass an object in 2 diffrent ways, the first way is by replacing `URL`.

```js
  await wumpfetch({
    'url': 'https://postboi.com/',
    ...WumpOptions
  });
```

The second way is by replacing `method`

```js
  await wumpfetch('https://postboi.com/', { ...WumpOptions });
```