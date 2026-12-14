# EMRI's lakers

lakers with EMRI's patches, as `emri-dk/unit-link` builds it: unit-link patches crates.io's lakers and lakers-shared with this repository.

- **History:** branch `emri/v0.8.0` starts at upstream's tag `v0.8.0`; every later commit is EMRI's, so `git diff v0.8.0` is the whole patch. Releases unit-link pins are tagged `v0.8.0-emri.N`.
- **Upstream:** <https://github.com/lake-rs/lakers>. Each patch is offered upstream.
- **Licence:** BSD-3-Clause, as upstream.
- **Patch:**
  - **Exporter labels up to 65535.** RFC 9528 §4.2.1 makes the exporter label a uint, from a registry whose private-use range is 32768 to 65535 (§10.1). lakers 0.8.0 wrote the KDF info label as one raw byte, so only labels 0 to 23 encoded as CBOR. `encode_info` now takes a `u16` and writes it in its shortest uint encoding. `edhoc_exporter` keeps its `u8` label, so callers don't change, and `edhoc_exporter_with_label` takes any `u16`; the internal KDF labels stay `u8`. unit-link's pairing proofs use label 32768 (ULP-001 §8.5, ULS-4-16). Test: `encode_info_writes_the_label_as_a_shortest_uint`.
