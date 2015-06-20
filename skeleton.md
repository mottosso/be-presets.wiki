`be` dynamically allocates directories within a given project upon an artist entering a task, but sometimes a statically defined hierarchy makes more sense.

<br>
<br>
<br>

### introduction

When you define a template, you define what is "to become" a directory structure, but it isn't actually created. In some projects, there may be directories that isn't directly related to a task, such as a shared directories, or project metadata.

You can create such a hierarchy, either in full or in part. Such a hierarchy is referred to as a "skeleton".

<br>
<br>
<br>

### sharing skeletons

To include a skeleton with your preset, simply add the top-most directory to your `package.json`.

```json
{
    "schema_version" : "0.0.1",
    "type" : "bepreset",
    "contents": [
        "myskeleton"
    ]
}
```

And the skeleton will be included whenever a new project using this preset is created.