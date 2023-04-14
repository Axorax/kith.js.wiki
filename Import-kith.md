#### ES6

```js
import kith from 'kith';

const pass = new kith();
```

#### Commonjs

```js
const kith = require('kith');

const pass = new kith();
```

---

**NOTE:**

A lot of the code examples don't use console.log() to print out the value.
So, if you are copy and pasting the code make sure to console.log() the value.

Some ways to console.log() the values are:

```js
const pass = new kith();

console.log(pass.test('abc'));
```

```js
const pass = new kith();
const test = pass.test('abc');

console.log(test);
```