# YAPP catalog

This repository owns the developer toolchain definitions used by the [YAPP CLI](https://github.com/sukumaar/yapp). The root [catalog.yaml](catalog.yaml) defines pinned releases, upstream archives, SHA-256 checksums, command links, and runtime requirements.

## How it connects to YAPP

The CLI's `yapp update` command downloads this repository's `main`-branch catalog over HTTPS, validates it, and atomically saves it as `~/.yapp/catalog.yaml`. Install, info, and uninstall read that saved copy. Users refresh it with:

```sh
yapp update
yapp info go
yapp install go
```

Publish catalog changes by committing and pushing them to `main`. Users receive them on their next `yapp update`. Tool version and checksum changes can be published independently of CLI releases. New schema fields or installation behavior require compatible changes in the CLI parser first.

Updating the catalog does not upgrade installed tools. YAPP currently requires uninstalling and reinstalling a tool to replace its installed release.

## Contributing tool updates

- Select final stable releases. Keep Scala on its supported LTS line and Python on the newest stable version available from Astral standalone builds.
- Verify archive URLs and SHA-256 checksums against upstream release metadata for each supported platform.
- Check extraction layout, executable paths, and command links. Preserve app IDs and aliases used by existing installations.
- Keep configuration declarative. Paths and environment settings must contain validated data. Installation behavior belongs in the CLI's Go code.

The [CLI architecture document](https://github.com/sukumaar/yapp/blob/main/ARCHITECTURE.md) describes the schema and validation rules. The [CLI catalog package](https://github.com/sukumaar/yapp/tree/main/internal/catalog) owns the parser.

For local testing, keep `yapp/` and `yapp-catalog/` alongside each other. Build the CLI with `make build` from `yapp/`, then copy this catalog to a disposable user's `~/.yapp/catalog.yaml` and inspect it using `yapp/build/yapp info <app-id>` with that user home. Run the CLI's `go test ./...` after parser changes. Its catalog fixture is an independent snapshot for offline tests.

## Trust and forks

YAPP trusts this GitHub repository over HTTPS. Download checksums verify archives against the catalog. Catalog signatures and rollback protection are not implemented.

Forks can publish their own catalog by changing `SourceURL` in the CLI's `internal/catalog/store.go`. The catalog repository contains data and documentation, while the CLI repository owns downloading, validation, installation, and local state.
