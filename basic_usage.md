# Basic usage of wumpfetch
## wumpfetch(url: string | object, method?: string | object): object
Create a request to `url` or `options.url`
```js
// Only using an URL
const req = await wumpfetch('https://aws.random.cat/meow', { chaining: false });
console.log(req.json());
/// => { file: 'https://purr.objects-us-east-1.dream.io/i/100_-_rURSo7L.gif' }

// Custom URL options
const req = await w('https://aws.random.cat/meow', {
  chaining: false,
  headers: {
    'User-Agent': 'Project/0.0.1'
  }
});
console.log(req.json());
/// => { file: 'https://purr.objects-us-east-1.dream.io/i/100_-_rURSo7L.gif' }

// Only custom URL options
const req = await w({
  url: 'https://aws.random.cat/meow',
  chaining: false,
  headers: {
    'User-Agent': 'Project/0.0.1'
  }
});
console.log(req.json());
/// => { file: 'https://purr.objects-us-east-1.dream.io/i/100_-_rURSo7L.gif' }
```

### Chaining methods
You can also chain methods
```js
const req = await w('https://my-site.com/postboi', { method: 'POST' })
	.timeout(1000) // Set a 1s timeout
	.query('video', 'wumpboye') // Add a query
	.header({ 'Authorization': 'Pablito' }) // Set a header
	.body({ x: 'y', z: 1, beep: 'boop', chocolate: true }) // Send a JSON body
	.send(); // Finish the chain by sending the rquest

console.log(r.json());
/// => { headers: { 'Authorization': 'Pablito' }, body: { x: 'y', z: 1, beep: 'boop', chocolate: true } }
```