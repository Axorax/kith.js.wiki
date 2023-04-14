```js
const pass = new kith();

const gen = pass.generate(10); // length = 10

console.log(gen);
```

output:

```js
APsul2@t*UD
```

#### • Define custom character set

```js
const pass = new kith();

const gen = pass.generate(10, {
    characters: 'abc'
});

console.log(gen);
```

output:

```js
aaaaaccacbc
```

#### • Generate and check random password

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