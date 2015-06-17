This page covers how you can submit a new preset for `be` for everyone to enjoy.

<br>
<br>
<br>

### create package.json

Every `be` preset must contain a `package.json` of at minimum two keys.

```json
{
    "schema_version" : "0.1.0",
    "type" : "bepreset",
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