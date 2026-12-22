# Signed Release Verification — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The local gate verifies a manifest signature using an independently trusted public key.

## Security boundaries

It checks SHA-256 evidence bindings and rejects high/critical findings, malformed evidence and tampering.

No real OCI registry lookup, artifact build, scanner execution or key management service is implemented.

## Verification and failure behavior

Tests create disposable RSA keys and synthetic scanner/SBOM data; no keys are committed.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add real scanner and SBOM generation, identity-bound attestations, registry verification, provenance and policy exemptions.
