# Contributing Modules to the Registry

## Submission Process

1. **Build your module** — follow the [module template](https://github.com/The-Mad-Architects/familiar-module-template)
2. **Create a GitHub Release** — tag with your version (e.g., `v0.1.0`), attach tarball: `{id}-v{version}.tar.gz`
3. **Sign your release** — see [SIGNING.md](./SIGNING.md) for ed25519 signature generation
4. **Fork this repo** and add your entry to `registry.json`
5. **Submit a PR** using the provided template

## Requirements

Your module MUST:
- Have a `manifest.js` at the root following [Connection Standard v1](https://github.com/The-Mad-Architects/familiar)
- Include `start(deps)`, `stop()`, and `health()` lifecycle exports
- Have a GitHub Release with a signed tarball
- Include all required fields in the registry entry

## Required Registry Entry Fields

| Field | Description |
|-------|-------------|
| `id` | Unique module identifier (e.g., `your-namespace.module-name`) |
| `name` | Human-readable display name |
| `version` | Semver version matching the release tag |
| `repo` | GitHub `owner/repo` path |
| `checksum` | `sha256:<hex>` of the tarball |
| `signature` | `ed25519:<base64>` signature of the tarball |
| `signingKey` | PEM or `ed25519-pub:<base64>` public key for verification |

## Optional Fields

`description`, `author`, `tags`, `stability`, `permissions`, `size`, `requires`, `enhancedBy`, `minFamiliarVersion`

## Review Process

- **SLA:** 48 hours for initial review
- **Automated checks:** JSON validation, field presence, repo existence, semver format
- **Manual review:** Code scan for security concerns, manifest validation

## What Gets Rejected

- Missing `manifest.js` in the module repo
- Invalid or missing ed25519 signature
- Malicious or excessive permissions without justification
- Modules that attempt to bypass sandboxing
- No GitHub Release / unreachable tarball URL
- Spam or placeholder entries without functioning code
