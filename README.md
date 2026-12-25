# Homebrew Tap for Lutine

Official [Homebrew](https://brew.sh) tap for [Lutine](https://github.com/lutine-dev/lutine) — the runner-agnostic OpenTofu/Terraform plan review & risk CLI.

## Install

Supports macOS (Apple Silicon and Intel) and Linux (`arm64` and `amd64`):

```bash
brew install lutine-dev/tap/lutine
```

## Upgrade

```bash
brew upgrade lutine
```

## Verify provenance

Release archives carry signed GitHub build provenance attestations. To verify a downloaded release archive directly:

```bash
gh attestation verify <archive> --repo lutine-dev/lutine
```

See [lutine-dev/lutine](https://github.com/lutine-dev/lutine) for documentation, usage examples, and release notes.

## License

Licensed under the [Apache License 2.0](LICENSE).
