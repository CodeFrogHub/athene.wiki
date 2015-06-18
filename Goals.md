# Goals

* mvc
* blueprints
* engines
* orm
* npm
* cli
* js / cs
* mincer
* default configurations (CoC)
* predefined structure

# Default target folder structure

```
ProjectFolder
├── app
| ├── assets
| | ├── images
| | ├── scripts
| | | └── application.{js|coffee}
| | |
| | ├── styles
| | | └── application.{css|less}
| | |
| | ├── templates
| | └── bower_components
| |
| ├── controllers
| | └── application_controller.js
| |
| ├── filters
| ├── models
| ├── services
| └── views
|   ├── layouts
|   | └── application.ejs
|   |
|   └── application
|     └── 400.ejs
|     └── 500.ejs
|     └── index.ejs
│
├── db
│ ├── migrations
| └── fixtures
|   └── [anything].js
│
├── config
| ├── environments
| | ├── development.js
| | └── production.js
| |
| ├── locales
|   | └── en.js
|   |
| ├── application.js
| ├── databases.js
| ├── local.js
| ├── routes.js
| └── [anything].js
│
├── test
| ├── assets-unit
| ├── e2e
| ├── integration
| ├── unit
| └── helper.test.js
│
├── .bowerrc
├── .gitignore
├── athene.json
├── bower.json
├── package.json
└── app.js
```
