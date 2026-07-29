# Familiar Module Registry

Community module catalogue for [Familiar](https://github.com/The-Mad-Architects/familiar).

## How It Works

Familiar's Module Catalogue fetches `registry.json` from this repo to discover available community modules. The registry is cached locally for 24 hours.

## Submitting a Module

1. Create your module repo under any GitHub org/user
2. Structure your module with a `manifest.js` at the root
3. Create a GitHub Release with a tarball: `{module-id}-v{version}.tar.gz`
4. Sign the tarball with the registry ed25519 key (see SIGNING.md)
5. Submit a PR adding your module entry to `registry.json`

## Registry Entry Schema

```json
{
  "id": "familiar.your-module",
  "name": "Your Module",
  "description": "What it does",
  "author": "your-github-org",
  "repo": "your-org/familiar-your-module",
  "version": "1.0.0",
  "requires": ["brain.db"],
  "enhancedBy": [],
  "minFamiliarVersion": "0.2.0",
  "stability": "experimental",
  "tags": ["category"],
  "permissions": ["brain.read"],
  "size": "45KB",
  "checksum": "sha256:<hex>",
  "signature": "ed25519:<base64>",
  "signingKey": "ed25519-pub:<base64>"
}
```

### Required Fields

- `id` — unique module identifier (e.g., `familiar.pulse`)
- `name` — display name
- `version` — semver
- `repo` — GitHub `owner/repo`
- `checksum` — `sha256:<hex>` of the release tarball
- `signature` — `ed25519:<base64>` signature of the tarball
- `signingKey` — public key used for verification

### Optional Fields

- `description`, `author`, `tags`, `stability`, `permissions`, `size`, `enhancedBy`, `minFamiliarVersion`, `requires`

## Versioning

- `registry.json` has a `version` field (currently `1`)
- Adding optional fields is non-breaking
- Removing/renaming required fields is breaking (bumps version)
- Familiar clients ignore unknown fields (forward-compatible)
