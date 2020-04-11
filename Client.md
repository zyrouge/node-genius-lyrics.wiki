### Creating an Actual Client
* **Method 1**
```js
const genius = require("genius-lyrics");
const Genius = new genius.Client('your-genius-token');
```
* **Method 2**
```js
const genius = require("genius-lyrics");
const Genius = new genius('your-genius-token');
```
Visit [Genius Developers Page](https://genius.com/developers) for a Token

---

#### Properties
* [tracks](https://github.com/zyrouge/genius-lyrics/wiki/Tracks)
* [artists](https://github.com/zyrouge/genius-lyrics/wiki/Artists)
* [key](#key)
* [version](#version)

#### Methods
* [fetcher](#fetcher)

---

## Properties

### key

Usage: `.key`

Genius Lyrics Client's API Key

Returns: `string`

Example:
```js
console.log(Genius.key)
```

### version

Usage: `.version`

Genius Lyrics Package Version

Returns: `string`

Example:
```js
console.log(Genius.version)
```

---

## Methods

### fetcher

Usage: `.fetcher(endpoint)`

Fetches the Endpoint

***Note: This is only for Advanced-Usage***

Parameter | Type | Description
----------|------|------------
`endpoint` | string | Fetches using *node-fetch*. Refer [this](https://docs.genius.com/)

Returns: `Promise {<pending>}`

Example:
```js
Genius.fetcher('https://api.genius.com/search?q=faded')
.then(res => console.log(res))
.catch(e => console.error(e));
```
