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

### anatomy of a preset

A preset consists of one of more `be` configuration files, primarily `templates.yaml` and `inventory.yaml`.

Here are the supported files that may be part of any preset.

```yaml
- be.yaml: Per-project configuration for `be`
- inventory.yaml: Full project inventory
- templates.yaml: Templates for items in inventory
- environment.yaml: Per-project environment variables
```

In addition, all presets must contain a `package.json` with metadata about the preset, primarily it's "type" and "schema" version (don't worry, you can just copy the example below), but also which specific files to include from this preset when creating a new project.

**package.json example**

```json
{
    "schema_version" : "0.0.1",
    "type" : "bepreset"
}
```

Unless specified, `be` will include the default files listed above. If you would rather exclude certain files, or include other dependent files such as aliases or scripts, you can add them to the "contents" portion of `package.json`.

```json
{
    "schema_version" : "0.0.1",
    "type" : "bepreset",
    "contents": [
        "inventory.yaml",
        "mydatafile.bin",
        "custom_directory",
    ]
}
```

Just keep in mind that these files will occupy the root of any newly created project and may interfere with the.. "preferred level of cleanliness" for anyone using your preset if you end up having too many files with too many odd names.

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