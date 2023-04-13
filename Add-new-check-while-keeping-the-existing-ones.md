With the previous code related to adding checks, it would remove the existing checks and over-ride them with the new ones. With this method, it will add a new check to the existing ones.

```js
const pass = new kith();

pass.addCheck('checkName', {
    "score": 15,
    "code": "lol" // does it have the word "lol" in the password
});
```