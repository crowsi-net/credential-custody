# Proposal: source-bound acceptance on disposable Linux runners

Status: design only. This document neither registers a runner nor enables a
workflow. Existing workflows, required checks, branch protection, receipt policy
and merge decisions remain unchanged. Activation needs a separately reviewed
implementation and operator approval. This proposal is independent of PR #38.

## Purpose and prerequisites

GitHub remains the source of record. A daily development environment may run
portable checks, but cannot claim namespace or actual Secret Service acceptance
when its prerequisites are absent. A designated CI execution pool should provide
those prerequisites without depending on a named personal computer.

Use one fresh Linux VM per acceptance attempt, then destroy the whole VM on
success, failure, cancellation or timeout. Reusing a persistent self-hosted runner
for untrusted source is prohibited. Ephemeral runner registration alone does not
make an existing host disposable: its disks, services, caches and credentials must
also have no cross-job lifetime. Containers alone are not the proposed boundary.

The VM image must already provide:

- A non-root task user with no sudo, host administration socket or cloud metadata
  credentials; all source and dependencies are treated as executable untrusted code.
- Rust matching `rust-toolchain.toml`, including rustfmt and Clippy, Node capable
  of the existing `.mts` commands, and the committed Cargo lockfile. Resolve only
  the repository's official declared dependency sources; use `--locked`.
- Native GLib/GIO/libsecret development dependencies, DBus, GNOME Keyring, and
  every utility used by the existing namespace helper and acceptance scripts.
- Unprivileged user, mount, PID and network namespaces under the image's existing
  security policy, and secure store-path ancestry accepted by the implementation.
  Missing capabilities or invalid ancestry fail admission. A job must never use
  sudo, change ownership of host paths, relax sysctl/LSM/seccomp restrictions or
  fabricate SDK metadata to make these checks pass.
- Synthetic state only, private temporary directories, bounded process lifetime
  and destruction independent of test code. No real accounts, imported secrets,
  desktop keyrings, production trust stores or persistent shared workspaces.

The repository selects Rust `1.97`, not a complete patch identifier. A future
implementation must record the resolved compiler version and immutable image
identity in run metadata; changing that selection is a separate reviewed change.

## Event and execution trust boundaries

A public PR, its title, branch, files, receipts and artifacts are untrusted input.
An ordinary `pull_request` event must not route its code onto a persistent
self-hosted machine or a machine with secrets. Do not execute PR code from
`pull_request_target`, a privileged `workflow_run` consumer, or a privileged
`workflow_dispatch` context. A draft PR is not a security boundary.

A future trusted controller may accept a manually reviewed full 40-character
commit SHA, resolved in this repository, from a workflow definition already
reviewed on the default branch. Review must bind the source SHA, controller
revision and requested test profile. Never interpolate PR text into shell code;
validate identifiers as data. Mutable branch names, PR numbers and synthetic
GitHub PR merge refs are not substitutes for the reviewed head SHA.

The controller resolves and exports that exact tracked source into the fresh VM,
then removes all checkout and provisioning credentials before executing source.
The execution guest receives no GitHub token, OIDC capability, runner registration
identity, artifact-upload credential, repository secret or infrastructure secret.
A normal self-hosted Actions job executing arbitrary repository commands is not
sufficient evidence that these identities are isolated. Keep orchestration and
credential handling outside the source-execution boundary. Protect that boundary
from controller files, writable shared mounts, agent endpoints and metadata APIs.
If a future platform cannot enforce this separation, do not activate the design.

The controller uses read-only source access and no publication identity. Any
credentialed result collector runs outside the guest, reads only bounded declared
regular files as data, rejects symlinks/path traversal, and never executes guest
scripts or interpolates guest output. Separate jobs alone are insufficient if
they share a persistent machine, writable filesystem or identity.

Dependency fetching must retain normal TLS verification. A future implementation
must document allowed dependency endpoints and prevent guest access to private
networks and management services without weakening the repository's tests. No
external attack, live provider account or production-system reproduction is part
of acceptance.

## Inert configuration sketch

This YAML is a design schema, not a GitHub Actions workflow or a supported runner
configuration. The pool identifier is illustrative and names no actual resource.
Do not copy it into `.github/workflows`. No controller or VM provisioner is
implemented by this proposal.

```yaml
proposal_version: 1
activation: disabled
trigger:
  kind: reviewed_manual_request
  workflow_source: reviewed_default_branch_revision
  source_repository: crowsi-net/credential-custody
  source_revision: required_full_reviewed_commit_sha
execution:
  pool: proposed_disposable_linux_acceptance
  unit: fresh_vm_per_attempt
  user: non_root
  credentials: none
  persistent_state: none
  source_checkout: exact_tracked_source_without_git_credentials
  command: node --experimental-strip-types scripts/acceptance/local.mts run
  cleanup: destroy_entire_vm_on_every_terminal_state
collection:
  mode: external_bounded_data_only
  receipt: acceptance/evidence/<reviewed-source-sha>.json
  publish_raw_logs: false
  automatic_commit_or_push: false
  automatic_merge: false
```

The existing `local.mts run` requires a clean Git checkout to calculate its source
manifest. A future exporter therefore must preserve the exact Git path/mode/blob
manifest and commit objects needed by that command, while excluding credential
helpers, remote credentials and inherited Git configuration. A source tarball
without this metadata is insufficient. Verify the reconstructed checkout's HEAD,
tracked manifest and clean status before execution. Do not replace the existing
source digest with a hash of an unrelated archive.

## Receipt binding, collection and review

Execute the complete existing Linux profile unchanged. It includes namespace
bootstrap and isolated actual-provider acceptance, not just portable tests. Its
existing validation rejects failure, ignored/filtered tests, empty results and
source changes. If prerequisites fail, retain a failed-attempt status; do not make
an acceptance receipt, edit old receipts, invent totals or count a diagnostic
probe as a product test. Windows native DPAPI and full product journeys remain
outside this Linux profile, with the existing explicit exception preserved.

Preserve the original receipt only after an actual successful run. The trusted
controller separately records the requested and checked-out SHA, controller and
image revisions, repository, attempt/run identity and receipt-byte digest. Recheck
the source manifest externally against the reviewed commit and recompute
`sourceSha256` using the repository's canonical algorithm. Collect logs through a
protected channel for authorized review; expose no internal paths, identities,
infrastructure details or raw logs in a public PR. A metadata envelope is a design
requirement, not a new accepted receipt format in this proposal.

Source code can forge files inside its own execution environment. A JSON receipt,
log hashes and an uploaded artifact are execution claims, not independent proof
or signed remote attestation. Run identity and digest matching prevent accidental
source substitution but do not make untrusted test output authoritative. Review
exact source and actual execution logs before accepting a claim. Future storage
must enforce integrity, bounded retention and appropriate access; public Actions
artifacts must not be assumed private.

A maintainer may propose only the reviewed receipt for the unchanged source via
normal review. Recompute the digest at that proposed head, and leave the existing
receipt consistency check and every required merge check in place. Any tracked
source, policy, workflow or documentation change invalidates old evidence under
the existing policy; this design document itself therefore does not carry fresh
acceptance evidence. Do not bypass a failing gate for a documentation-only change.
No automatic receipt commit, push, PR edit, merge, release or deployment is added.

Before activation, separately review the controller implementation, disposable VM
lifecycle, identity isolation, event routing, evidence collector and failure paths;
update `docs/local-acceptance.md` and the workflow/source map to match the eventual
implementation. This proposal makes no claim that a pool is registered or that
namespace, keyring or full product acceptance has been executed.
