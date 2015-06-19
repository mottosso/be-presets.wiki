This page covers how to get started creating presets. For technical details, please refer to the [primary documentation][1]

[1]: https://github.com/mottosso/be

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