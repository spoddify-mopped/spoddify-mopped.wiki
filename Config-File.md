Spoddify Mopped can be configured using a config file in `json` format. The default path is the directory in which Spoddify Mopped was started.
This can be specified using the `--config-path` flag.

The config file looks like this:

```json
{
  "app": {
    "name": "SpoddifyMopped"
  },
  "customPluginPaths": ["/path/to/plugins"],
  "plugins": {
    "spoddify-mopped-someplugin": {
      "key": "value"
    }
  },
  "server": {
    "port": 8080,
    "dataPath": "./"
  },
  "spotify": {
    "clientId": "<YOUR_SPOTIFY_CLIENT_ID>",
    "clientSecret": "<YOUR_SPOTIFY_CLIENT_SECRET>",
    "redirectBaseUri": "http://localhost:8080"
  },
  "spotifyd": {
    "backend": "alsa",
    "enabled": true,
    "path": "spotifyd"
  }
}
```

# app

Application specific config.

## name

This configures the name of the application used to set the name of the Spotify player.

- Type: `string`
- Default: `SpoddifyMopped`

# customPluginPaths

Configure custom paths where installed plugins are located. This can also be a direct path to a single plugin.

- Type: `Array<string>`
- Default: `[]`

# plugins

Configuration for installed plugins.

- Type: `Map<PluginIdentifier, Map<string, any>>`
- Default: `{}`

# server

Server specific config.

## port

Port of the http server. Ports below `1024` may require root rights

- Type: `integer`
- Default: `8080`

## dataPath

Path of the database file.

- Type: `string`
- Default: `./`

# spotify

Spotify specific config.

## clientId

Client id of your Spotify developer app.

- Type: `string`

## clientSecret

Client secret of your Spotify developer app.

- Type: `string`

## redirectBaseUri

The base path of the redirect uri.
This should match with the configured redirect uris in your Spotify developer dashboard.

- Type: `string`
- Default: `http://localhost:8080`

# spotifyd

Spotifyd specific config.

## backend

The audio backend used by the Spotifyd player. The available backends are depending on your platform.

- Type: `string`
- Default: `alsa`
- Permitted Values: `alsa`, `pulseaudio`, `portaudio`, `rodio`

## enabled

This configures whether the embedded Spotifyd player is enabled or not.
If you want to disable it and use an own instance of Spotifyd, the player's name should match with the `app:name`.

- Type: `boolean`
- Default: `true`

## path

Path to the Spotifyd binary. This requires the [Spotifyd fork](https://github.com/spoddify-mopped/spotifyd) which enables oauth login.

- Type: `string`
- Default: `spotifyd`

