### Anatomy of a preset

A preset consists of one of more `be` configuration files, primarily `templates.yaml` and `inventory.yaml`.

Here is the full list of supported files that may be part of any preset.

```yaml
- be.yaml: Per-project configuration for `be`
- inventory.yaml: Full project inventory
- templates.yaml: Templates for items in inventory
- environment.yaml: Per-project environment variables
```