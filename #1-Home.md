👋 Hey there! Welcome to the kith.js wiki

❓ What is kith.js?
> kith.js is a powerful JavaScript library for password strength checking. It not only returns a score but also provides a dictionary full of additional information. You can set a reject score, and if the password's score falls below it, it will return 'rejected' as true. With kith.js, you can also generate random passwords effortlessly.

Install kith.js

```
npm i kith
```

Example code:

```js
import kith from 'kith';
const pass = new kith();

console.log(pass.test('abc'));
```

<details>
<summary>Wiki pages in order</summary>

* [Home](https://github.com/Axorax/kith.js/wiki)

* [Installation](https://github.com/Axorax/kith.js/wiki/Installation)

* [Import kith](https://github.com/Axorax/kith.js/wiki/Import-kith)

* [Test password strength](https://github.com/Axorax/kith.js/wiki/Test-password-strength)

* [Generate random password](https://github.com/Axorax/kith.js/wiki/Generate-random-password)

* [Generate and check random password](https://github.com/Axorax/kith.js/wiki/Generate-and-check-random-password)

* [new kith() with options](https://github.com/Axorax/kith.js/wiki/new-kith()-with-options)

* [Common list for particular test](https://github.com/Axorax/kith.js/wiki/common-list-for-particular-test)

* [Add new check while keeping the existing ones](https://github.com/Axorax/kith.js/wiki/Add-new-check-while-keeping-the-existing-ones)

* [Fix: Cannot use import statement outside a module](https://github.com/Axorax/kith.js/wiki/Fix:-Cannot-use-import-statement-outside-a-module)

</details>

---

**Links**

[npmjs - https://www.npmjs.com/package/kith](https://www.npmjs.com/package/kith)

[GitHub - https://github.com/Axorax/kith.js](https://github.com/Axorax/kith.js)

[Wiki - https://github.com/Axorax/kith.js/wiki](https://github.com/Axorax/kith.js/wiki)

[Support kith.js - https://www.patreon.com/axorax](https://www.patreon.com/axorax)
