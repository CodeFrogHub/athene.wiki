
## Commands
### ``` generate controller ```
``` TODO: coming soon ```

### ``` generate model ```
``` TODO: coming soon ```

### ``` generate view ```
``` TODO: coming soon ```

### ``` generate migration ```
``` TODO: coming soon ```

### ``` generate filter ```
``` TODO: coming soon ```

### ``` generate service ```
``` TODO: coming soon ```

### ``` generate policy ```
``` TODO: coming soon ```

### ``` generate scaffold ```
``` TODO: coming soon ```

### ``` generate api ```
``` TODO: coming soon ```

## Custom Generator
``` TODO: coming soon ```

### Custom Generator Folder Structure

```
GeneratorFolder
├── templates
| ├── coffee
| | └── [anything/relative/from/ProjectFolder].{any}
| |
| └── js
|   └── [anything/relative/from/ProjectFolder].{any}
|
├── package.json
└── index.js
```

### Custom Generator ``` index.js ```

```JavaScript
module.exports = {
  config: {
    defaultOptions: {

    }
  },
  generate: function(application, options) {
    // modify options to pass informations to templates
    // modify application (e.g. routes or whatever)
    // e.g. application.config.routes.addRoute
  },

  destroy: function(application, options) {
    // matching template files will be automatically
    // deleted.
    // restore modifications on application
    // (e.g. routes or whatever)
    // e.g. application.config.routes.removeRoute
  }
};
```

### Default Generator Options

```
coffee: false
force: false
bail: true
```

### Definable Generator Options
