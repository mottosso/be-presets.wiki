This page covers how you can submit a new preset for `be` for everyone to enjoy.

<br>
<br>
<br>

### license

All `be` packages must be licensed under CC0 1.0 Universal - that is, under the public domain. You can pick this license when you create a new repository on GitHub, or create the file yourself containing [this](https://creativecommons.org/publicdomain/zero/1.0/legalcode) and store it as `LICENSE` at the root of your repository.

- [Read more about CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

<br>
<br>
<br>

### create package.json

Every `be` preset must contain a `package.json` of at minimum two keys.

```json
{
    "schema_version" : "0.1.0",
    "type" : "bepreset"
}
```

These are optional.

```json
{
    "details": "https://github.com/mottosso/be-helloworld",
    "author": "Marcus Ottosson"
}
```

<br>
<br>
<br>

### submit a preset

Presets are registered as their username/repo combination, e.g. `mottosso/be-ad`.

1. Fork this repository
2. Add your repository to `presets.json`
3. Submit a pull-request

Your preset, once merged, will then be available via `be`.

```bash
$ be new mypreset
```