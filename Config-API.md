These options can be passed as an object to `rupert`, though best practice
for servers is to place them in a dedicated `server.json`.

### `name`

Required. The name for the app.

### `hostname`

Optional. The hostname to server on. Will use `HOST` from the environment, or
`os.hostname()` as a default.

### `port`

Optional. Integer port to listen on. Defaults to 8080.

### `stassets`

Optional. A configuration for the underlying `stassets` compiler. If `false`,
completely disables `stassets`. For more information, see the [`stassets`
docs][stas].

[stas]: https://github.com/RupertJS/stassets#configuration

#### `stassets.root`

Required. The root directory for `stassets` client files, relative to
`global.root` specified in the root js file. If an array, specifies the root
directories for a [cascading file system](https://github.com/RupertJS/stassets#cascading-file-system).

#### `stassets.vendors`

Optional. Additional vendor root directories and files. [Cookbook: Adding Vendors](https://github.com/RupertJS/rupert/wiki/Cookbook:-Add-Vendor-Libraries)

#### `stassets.scripts`

Additional configuration for stassets scripts files.

##### `stassets.scripts.types`

An array to fill part of the script lookup glob. Every string in the `types` array is put in a glob like `./src/client/**/*<type>.{js,coffee}` where `./src/client` is the prefix from above, `<type>` is the string from this array, and `{js,coffee}` come from the list of available script renderers.

##### `stassets.scripts.compress`

Boolean, default false. Apply a minification step to the finished `application.js` content.

### `routing`

Optional. Array of glob paths. Any file matching that glob will be loaded and
called as a function taking `app`, a reference to the application server, and
`config`, a reference to this configuration object.

### `static`

Optional. Object of virtual to logical folder paths. Requests to folders starting in a key path will be served statically from the logical path. EG, with images at `src/client/assets/img/`, a request for `img/nav/logo.png` would need a configuration like: `"static": { "img": "./src/client/assets/img/" }`

### `log`

Optional. Settings for the logger.

#### `level`

String. Suppress warnings below this level. Default `'http'`. Defined levels, from lowest to highest, are `silly`, `data`, `debug`, `verbose`, `http`, `info`, `warn`, `error`, `silent`. Override with `LOG_LEVEL` in the environment.

#### `format`

String. Format string for HTTP messages, via [morgan](https://github.com/expressjs/morgan#predefined-formats). Default `'tiny'`. Override with `LOG_FORMAT` in the environment.

### `tls`

Optional. If present, will configure the server to use SSL encryption for all
connections. If `true`, will load TLS using default values.

#### `tls.port`

Optional. Port for HTTPS to listen on. Defaults to 8443.

#### `tls.key`

Optional. Path to server private key. Defaults to
`"#{global.root}/env/server.key"`.

#### `tls.cert`

Optional. Path to server public certificate. Defaults to
`"#{global.root}/env/server.crt"`.

#### TLS Autogeneration

If `tls` is true, but either `key` or `cert` (or both) are missing, Rupert will dynamically generate an unsigned, 24 hour certificate for testing.