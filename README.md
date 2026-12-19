# command-center-catalog

The module list that [command-center](https://github.com/bbnet90/command-center) downloads.

The app uses `catalog.toml` only together with a matching `catalog.toml.sig`,
an Ed25519 signature made with the maintainer's private key. A change to
`catalog.toml` that is not signed again is ignored by the app, so never edit the
file without signing it:

```
python tools/catalog_sign.py sign catalog.toml ~/catalog-signing.key --bundle src/command_center/data/catalog.toml
```

Run that in a command-center checkout, on your own computer. It raises the
`sequence` number, sets a new `expires` date, signs, and writes
`catalog.toml.sig`. Commit both files, and the bundled snapshot in command-center
with them. The private key must never be committed or shared.
