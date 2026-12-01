# ComposeFS reproducibility boundary

Scope: what `bootc-migrate` expects to stay the same when it imports one
image into two separate stores of composefs, and what can change. This is an
evaluation record (issue #468). It does not claim that the seal fails. It is not
a signed provenance statement.

## Content-derived identities (expected stable)

Stable for the same OCI digest, the same writer (native `composefs-oci`
version and transform options) and the same configuration:

| Identity | Where it comes from | Used as |
|----------|---------------------|---------|
| Manifest / pulled config digest | The registry image (`pull_image`) | Input key |
| EROFS fs-verity digest | `create_image` (`composefs_native.rs`): the sha512 of the EROFS built from the layers | The `composefs=` karg value |
| Sealed config digest | `seal_image`: the pulled config plus the fs-verity label, written back as a splitstream | The identifier recorded for boot-time lookup |

The digest of the sealed config differs from the digest of the pulled config by
design. It includes the seal label. This is not a reproducibility failure.

## Machine- and run-specific state (expected to vary, not compared)

- Repository path, object-store fan-out layout, and file times on disk.
- Which objects were already present. When a migration resumes, it reuses them.
- Migration state: `/etc`, `/var`, `/home` contents, the ESP, boot entries,
  and the machine-id. These are per host and are not part of any digest above.
- Timestamps and logs written by the migration run.

## Writer differences

The legacy `cfsctl`-style writer and the native writer use different
composefs-oci generations and different transform options. The native path pins
the default xattr filter that allows only listed names, and this filter
reproduces the composefs-oci 0.7 digest. The two writers can give different EROFS
digests for the same image. Such a difference is expected and is not a failure.
Compare digests from the same writer only. The target-image generation selection
in `composefs.rs` picks the writer.

## What is checked

`composefs_native::tests::identical_inputs_in_two_fresh_stores_yield_identical_identities`
builds the same one-layer image in two new temporary stores. It asserts that
these three digests match: the pulled config, the EROFS fs-verity and the sealed
config. It also asserts that each store passes `verify_store_integrity`. The test
sits next to `create_and_seal_against_a_real_store`. That test covers the full
life of one store.

## What is not covered

- Real multi-layer images with hard links, xattrs, SELinux labels and device
  nodes; the fixture is a single minimal layer.
- Whether a migrated guest boots. Compatibility needs the disposable-VM e2e
  scenarios (see `testing.md`); this document does not claim it.
- This work proposes no timestamp change or other writer change. No divergence
  appeared that would justify one. This work adds no cosign keys and no public
  attestations.
