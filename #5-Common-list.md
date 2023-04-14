If you added common list to `new kith()`, it would add a common list for all tests but with this code it will add a common list for only a particular test.

```js
const pass = new kith();

pass.test('abc', {
    common: [
        "abc"
    ]
})
```