# updater-ruby

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-ruby?label=version&color=blue)](https://github.com/SemRels/updater-ruby/releases/latest)
[![CI](https://github.com/SemRels/updater-ruby/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-ruby/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-ruby)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-ruby/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-ruby)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-ruby)](https://api.reuse.software/info/github.com/SemRels/updater-ruby)


Updates a literal Ruby gem version before tagging. Configure the file
explicitly: it must contain exactly one literal `VERSION = "1.2.3"` or
`spec.version = "1.2.3"` declaration. Single and double quotes and `.freeze` are
supported. Dynamic or ambiguous declarations fail without writing. Review the
file to ensure the matched declaration is your gem's version.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-ruby`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-ruby
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-ruby/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-ruby:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-ruby:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-ruby/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-ruby"
    phase: pre-tag
    args:
      file: lib/example/version.rb
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the Ruby file containing the version declaration. | - |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version to write. A leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Fallback when `SEMREL_VERSION` is empty. |
| `SEMREL_DRY_RUN` | When `true`, prints the proposed file content to standard output without writing. |

Prerelease versions are written as supplied; RubyGems normalizes hyphens to
`.pre.` when building the gem. Build metadata is rejected because RubyGems does
not support it. The file is replaced atomically through a temporary file in the
same directory.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-ruby/
