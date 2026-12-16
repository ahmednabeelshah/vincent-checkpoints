# Vincent private checkpoint custody

This private repository (numeric ID 1498863129) stores immutable checkpoint releases. Source, tests and research remain in [vincent-ai](https://github.com/ahmednabeelshah/vincent-ai). Never make this repository public or publish weights, signed download URLs or credentials.

## Current verified V9B release (2026-12-16)

- Release ID: 484448688
- Tag: v9b-bea9feceb327-4224272fc253c015191cfbe4
- Immutable: true; draft: false; six uploaded assets, 872249716 total bytes.
- Receipt SHA-256: 4224272fc253c015191cfbe4066bd157938ea57f4fb5ed4fe734990582cc8207
- Original checkpoint manifest SHA-256: bea9feceb327c662184baaba43d5f9a54a148ea5da7951c404e0c08c4479f661
- Owner's one-time Termux transfer completed. Do not download again from Databricks, repeat OAuth setup or require another manual upload for this version.

## Mandatory automatic recovery for normal ChatGPT

GitHub Releases is canonical custody. For the current connector, which cannot stream release binaries, the owner has already supplied a reusable private ChatGPT Library copy. For every new research session, discover and materialize the existing Library files directly; no owner intervention or phone upload. Use available file tools rather than past chat attachments or guessed paths.

1. List the user's Library (surface=library, recursive=true, sort=created_at, sort_order=desc; follow returned next_cursor if necessary). Select native Library entries named Vincent-V9B-1.zip, Vincent-V9B-2.zip and Vincent-V9B-3.zip (duplicate suffix "(1)" is acceptable only after identical content validation). Expected ZIP sizes in order: 419434398, 419430638, 33385392 bytes. Use actual returned file IDs. A previous authenticated listing and materialization of all three succeeded at these exact sizes without a new upload. Cross-session availability is subject to retained Library files and tool access.
2. Materialize all three with raw_file representation to a fresh private local directory. Use returned paths, not filenames guessed from a past runtime. Keep data separate from the public source tree.
3. Independently fetch release metadata by ID via the authorized GitHub connector. Verify exact repo identity/private visibility, immutable published release, exact asset names, sizes and SHA-256 digests. Extract only the six expected archive members using safe bounded streaming; reject duplicate members, unexpected names, symlinks and size/hash mismatch. In particular the receipt SHA-256 must match the pin above.
4. Use exact reviewed bridge/private_v9b_bundle.py from source commit a678eb175d2fc31075ca190d53d858fcde3146e8 to unpack the verified bundle in a fresh private volume and verify all original assets. Follow bridge/local-access.md and the source/dependency pins on bridge/local-execution-20261216 for native CPU admission. Reuse existing source and dependency artifacts if available; do not start paid/private Actions or new Databricks compute. If source or dependency access fails, report that separately rather than claim actual training.
5. Report measured restoration, inference, training, memory and evaluation evidence; no synthetic substitute or promotion based on a smoke test. Never publish private binary data or credentials to public vincent-ai.

If Library recovery is unavailable in a future session, report the exact blocker; do not request a repeat manual upload, Termux, Drive, OAuth reconnection or paid compute. Direct authenticated GitHub release binary-to-runtime retrieval is still unsupported by the current connector. Do not claim a permanent guarantee that Library retention or tool availability cannot change.

## Future checkpoint versions

Maintain immutable versioned releases and pin new receipts after integrity checks. The installed checkpoint-transfer workflow is optional and manual-only; its cost gates must remain closed unless all exact cost and quota conditions are verified. Private Actions compute allowance was exhausted at the time of V9B transfer. Do not dispatch it to retrieve the current version. Original setup guide: https://github.com/ahmednabeelshah/vincent-ai/blob/bridge/local-execution-20261216/bridge/github-checkpoint-storage.md

This handoff supersedes the old pending-transfer instructions. Fresh Library materialization has been verified by returned file sizes; checksum verification in the current continuation could not be executed because the local runtime tool was unavailable. New sessions must verify every digest before training.
