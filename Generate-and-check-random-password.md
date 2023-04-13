```js
const pass = new kith();

pass.generate(10, {
    test: true
});
```

output:

```js
{
    test: {
        score: 100,
        checks: {
            length: true,
            repeated: false,
            symbols: true,
            uppercase: true,
            lowercase: true,
            numbers: true
        },
        rejected: false
    },
    password: '3STf)@Q9#vY'
}
```