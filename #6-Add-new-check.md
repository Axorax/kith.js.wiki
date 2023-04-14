If you added `checks` to `new kith()`, it would remove the existing checks and over-ride them with the new ones. With this method, it will add a new check to the existing ones. Meaning that when you use `pass.test()` it will use the existing built-in checks and also use the check you added newly.

```js
const pass = new kith();

pass.addCheck('checkName', {
    "score": 15,
    "code": "lol" // does it have the word "lol" in the password
});
```