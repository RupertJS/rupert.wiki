## Q: How do I make use templates in Rupert?

Regardless of markup type (e.x.: Jade or HTML), templates are persisted in Rupert's templates.js file. Rupert intelligently stores templates as based off of the template's relative 'feature' directory name via `<dir>/<component name>-template.<ext>` format.

##### Consider the following structure:

- `main/template.jade`
- `main/content/content-template.html`
- `main/dashboard/panel-template.jade`

...the templates are now respectively accessible via:

- `window.Templates['main']`
- `window.Templates['main/content']`
- `window.Templates['main/dashboard/panel']`