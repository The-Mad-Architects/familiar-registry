# Module Signing

All modules in the Familiar registry must be cryptographically signed using Ed25519.

## How Verification Works

1. Module author creates a tarball release: `{id}-v{version}.tar.gz`
2. The tarball is signed with an Ed25519 private key
3. The signature (base64) and public key are included in the registry entry
4. When a user installs, Familiar verifies:
   - SHA-256 checksum of the downloaded tarball matches `checksum` field
   - Ed25519 signature of the tarball verifies against the `signingKey`

## Signing a Release

```bash
# Generate a keypair (one-time)
openssl genpkey -algorithm Ed25519 -out signing-key.pem
openssl pkey -in signing-key.pem -pubout -out signing-key.pub.pem

# Sign a tarball
openssl pkeyutl -sign -inkey signing-key.pem -in module.tar.gz -out module.tar.gz.sig

# Base64 encode the signature
base64 < module.tar.gz.sig

# Get checksum
shasum -a 256 module.tar.gz
```

## Registry Entry Fields

```json
{
  "checksum": "sha256:<hex from shasum>",
  "signature": "ed25519:<base64 of .sig file>",
  "signingKey": "ed25519-pub:<base64 of DER public key>"
}
```

## Official Registry Key

The official registry signing key is embedded in Familiar's catalogue module source code. Modules signed with this key are treated as first-party verified.

## Security Notes

- Private keys should NEVER be committed to any repository
- Each module author can use their own keypair
- The `signingKey` in the registry entry tells Familiar which key to verify against
- Tampered tarballs will fail both checksum and signature verification
