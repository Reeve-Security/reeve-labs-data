# Reeve Labs — open data

Signed, public **evidence** for MCP (Model Context Protocol) servers: identity,
declared facts, and change history. Free to inspect and verify.

This repository contains **only generated data artifacts** — no source code.
It is published and cryptographically signed by [Reeve](https://github.com/Reeve-Security),
an open tool that produces verifiable inventories of AI agent tooling.

## What this is

Reeve Labs publishes machine-readable, Sigstore-signed records describing
public MCP servers:

- **Identity** — publisher, name, version, and package coordinates.
- **Declared facts** — what each server's manifest/registry entry says it is.
- **Hosted endpoints** — declared remote transports, by URL digest.
- **Change history** — what changed between snapshots (description and metadata
  diffs over time).

Each published file ships with an adjacent `*.sigstore.json` bundle so anyone
can verify it came from Reeve's signed publish pipeline, unmodified.

## What this is **not**

- **Not a safe / unsafe verdict.** Reeve reports what a server *says it is, can
  do, and has done* — never whether it is "safe." Safety depends on your
  context, not on the artifact. See Reeve's positioning ADR (evidence, not
  safety verdicts).
- **Not behavioral / observed-behavior data** *(coming).* Sandbox-observed
  behavior of MCP servers is not in this dataset yet.
- **Not a live vulnerability feed** *(coming).* CVE correlation is not a live
  claim in this dataset yet.

## Verifying a file

Every artifact is signed with keyless Sigstore in Reeve's publish workflow.
Verify with [cosign](https://github.com/sigstore/cosign):

```sh
cosign verify-blob \
  --bundle <file>.sigstore.json \
  --certificate-identity-regexp '^https://github.com/Reeve-Security/reeve/\.github/workflows/.*$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  <file>
```

Signing is performed by the Reeve build pipeline (in the private `reeve`
repository); this data repository only **hosts** the signed output. The
certificate identity therefore points at
`Reeve-Security/reeve/.github/workflows/...`, not at this repository.

## License

Data in this repository is licensed under the [Apache License 2.0](./LICENSE).
