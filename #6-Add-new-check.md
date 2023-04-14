If you added `checks` to `new kith()`, it would remove the existing checks and over-ride them with the new ones. With this method, it will add a new check to the existing ones. Meaning that when you use `pass.test()` it will use the existing built-in checks and also use the check you added newly.

```js
const pass = new kith();

pass.addCheck('checkName', {
    "score": 15,
    "code": "lol" // does it have the word "lol" in the password
});

console.log(pass.test('hello-lol'))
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
    numbers: false,
    checkName: false
  },
  rejected: false
}

PC@DESKTOP-GM9A49E MINGW64 ~/Downloads/kith test
$ node index
{
  score: 80,
  checks: {
    length: true,
    repeated: false,
    symbols: true,
    uppercase: false,
    lowercase: true,
    numbers: false,
    checkName: true
  },
  rejected: false
}
```