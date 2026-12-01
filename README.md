# makeitsticker-config

Remote configuration for the Make It Sticker Android app. The app reads `config.json` from the `main` branch.

- `linkImportEnabled: false` turns off link import; sharing files keeps working.
- `providers` are tried in order. Set `enabled: false` to skip one.
- Increase `configVersion` with every change. Change `schemaVersion` only for breaking format changes.
