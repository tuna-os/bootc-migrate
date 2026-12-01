# ComposeFS reproducibility boundary

Scope: what `bootc-migrate` expects to be identical when the same image is
imported into two independent composefs stores, and what is expected to vary.
This is an evaluation record (issue #468), not a claim that sealing is broken
and not a signed provenance statement.

## Content-derived identities (expected stable)

Stable for the same OCI digest, the same writer (native `composefs-oci`
version and transform options) and the same configuration:

| Identity | Where it comes from | Used as |
|----------|---------------------|---------|
| Manifest / pulled config digest | The registry image (`pull_image`) | Input key |
| EROFS fs-verity digest | `create_image` (`composefs_native.rs`): the sha512 of the EROFS built from the layers | The `composefs=` karg value |
| Sealed config digest | `seal_image`: the pulled config plus the fs-verity label, written back as a splitstream | The identifier recorded for boot-time lookup |

The sealed config digest differs from the pulled config digest by design: it
gained the seal label. That is not a reproducibility failure.

## Machine- and run-specific state (expected to vary, not compared)

- Repository path, object-store fan-out layout, and file times on disk.
- Which objects were already present (a resumed migration reuses them).
- Migration state: `/etc`, `/var`, `/home` contents, the ESP, boot entries,
  and the machine-id are per host and are not part of any digest above.
- Timestamps and logs written by the migration run.

## Writer differences

The legacy `cfsctl`-style writer and the native writer use different
composefs-oci generations and transform options (the native path pins the
default allowlist-only xattr filtering, which reproduces the composefs-oci 0.7
digest). The same image can therefore yield different EROFS digests under the
two writers. A cross-writer digest difference is expected and is not treated
as a failure; only same-writer comparisons are meaningful. The target-image
generation selection in `composefs.rs` picks the writer.

## What is checked

`composefs_native::tests::identical_inputs_in_two_fresh_stores_yield_identical_identities`
fabricates the same one-layer image in two fresh temporary stores and asserts
that the pulled config digest, the EROFS fs-verity digest and the sealed config
digest match, and that each store passes `verify_store_integrity`. It sits next
to `create_and_seal_against_a_real_store`, which covers one store end to end.

## What is not covered

- Real multi-layer images with hard links, xattrs, SELinux labels and device
  nodes; the fixture is a single minimal layer.
- Whether a migrated guest boots. Compatibility needs the disposable-VM e2e
  scenarios (see `testing.md`); this document does not claim it.
- No timestamp or other writer change is proposed: no divergence was observed
  to justify one. No cosign keys or public attestations are introduced.
