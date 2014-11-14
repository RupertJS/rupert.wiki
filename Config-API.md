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
directories for a cascading file system.

#### `stassets.vendors`

Optional. Additional vendor root directories and files. [Cookbook: Adding Vendors](https://github.com/RupertJS/rupert/wiki/Cookbook:-Add-Vendor-Libraries)

### `routing`

Optional. Array of glob paths. Any file matching that glob will be loaded and
called as a function taking `app`, a reference to the application server, and
`config`, a reference to this configuration object.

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