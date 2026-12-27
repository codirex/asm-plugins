# asm-plugins

The plugin catalog of [Android Studio Mobile](https://github.com/codirex/android-studio-mobile).
The app reads `index.json` from this repository (**Plugins > Browse the catalog**) and downloads the
`.asmext` packages listed in it. Each entry carries the package's SHA-256 and size, and the app checks
both before it offers the install prompt.

```
index.json                   the catalog
packages/<id>-<version>.asmext   the packages the index points to
```

Catalog address used by the app:
`https://raw.githubusercontent.com/codirex/asm-plugins/main/index.json`

## Publishing the sample plugin

Run the **Publish sample plugin** workflow (Actions tab). It builds `samples/hello-plugin` from the
Android Studio Mobile repository, copies the package to `packages/`, and adds or updates its entry in
`index.json` with `tools/plugin_index.py`.

## Adding another plugin by hand

```
python3 plugin_index.py my.asmext \
  --url https://raw.githubusercontent.com/codirex/asm-plugins/main/packages/my-1.0.0.asmext \
  --index index.json
```

(`plugin_index.py` is `tools/plugin_index.py` of the Android Studio Mobile repository.) Packages are not
signed yet: the checksum protects against damage, not against a hostile catalog, so the app always
asks before installing.
