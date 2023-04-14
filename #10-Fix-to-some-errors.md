#### • Fix to `SyntaxError: Cannot use import statement outside a module`

Go to the `package.json` file for the project that you made. It should look something like this:

```js
{
    "name": "test-project",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
    },
    "keywords": [],
    "author": "",
    "license": "ISC",
    "dependencies": {
        "kith": "^1.0.0"
    }
}
```

Now, add `"type": "module"` to the package.json file.

```js
{
    "name": "test-project",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
    },
    "type": "module",
    "keywords": [],
    "author": "",
    "license": "ISC",
    "dependencies": {
        "kith": "^1.0.0"
    }
}
```