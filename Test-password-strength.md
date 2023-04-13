```js
const pass = new kith();

console.log(pass.test('abc'));
```

output:

```js
{
    score: 20,
    checks: {
        length: false,
        repeated: false,
        symbols: false,
        uppercase: false,
        lowercase: true,
        numbers: false
    },
    rejected: false
}
```