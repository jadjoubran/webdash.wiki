## Re-arrange webdash plugins

You can simply edit the order of the plugins in your `package.json`.
Plugins will be loaded in that order.
For example:

```
devDependencies: {
    "webadsh": "^1.0",
    "webdash-package-json": "^1.0",
    "webdash-performance-budget": "^1.0",
}
```

package-json will be shown before performance-budget. If you'd like to switch them, you'll need to change the order:

```
devDependencies: {
    "webadsh": "^1.0",
    "webdash-performance-budget": "^1.0",
    "webdash-package-json": "^1.0",
}
```