![](https://cloud.githubusercontent.com/assets/2152766/8178025/88473a6c-1402-11e5-80a6-ddc8481815ba.png)

presets for be, the minimal asset management system powered by the command-line.

- [[Home]]
- [[Submit a new preset|Submit]]

<br>
<br>
<br>

### Anatomy of a preset

A preset consists of one of more `be` configuration files, primarily `templates.yaml` and `inventory.yaml`.

Here is the full list of supported files that may be part of any preset.

```yaml
- be.yaml: Per-project configuration for `be`
- inventory.yaml: Full project inventory
- templates.yaml: Templates for items in inventory
- environment.yaml: Per-project environment variables
```