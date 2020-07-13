This is one of the, if not *the*, earliest entry-points that can be thrown

in fabric.mod.json
```json
...
  "entrypoints": {
    "gfh:prePreLaunch": [
      "path.to.my.EntryPoint"
    ]
  }
```
the class must implement `net.devtech.grossfabrichacks.entrypoints.PrePreLaunch`