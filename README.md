# Vincent private checkpoint custody

This repository stores immutable, private GitHub Release assets only. Source, tests and transfer logic remain in [vincent-ai](https://github.com/ahmednabeelshah/vincent-ai). Never make this repository public, add checkpoint binaries to Git history, expose signed asset URLs or publish credentials.

Repository identity: `1498863129`. The manually dispatched [checkpoint transfer workflow](.github/workflows/checkpoint-transfer.yml) is installed with fail-closed cost and owner guards. Do not enable it until the one-time admission below is complete.

## Admission (no transfer until all verified)

- Enable immutable releases in repository Settings > General > Releases.
- Provision the existing, separately authorized Files-scoped Runner secret directly in Actions secret `VINCENT_CHECKPOINT_EXPORT_CLIENT_SECRET`. No Jobs credential, no secret in source.
- Set Actions variable `VINCENT_IMMUTABILITY_VERIFIED=verified` only after verifying the immutable-release setting.
- Independently establish zero incremental cost for the pinned Databricks Files transfer and sufficient included GitHub Actions allowance with no paid usage. Set `VINCENT_ACTIONS_ZERO_COST_ADMITTED=verified` only then.
- Set `VINCENT_DATABRICKS_ZERO_COST_RECEIPT` to the exact owner-verified cost JSON described in the [source guide](https://github.com/ahmednabeelshah/vincent-ai/blob/bridge/local-execution-20261216/bridge/github-checkpoint-storage.md). Repository ID is already hard-pinned in the installed workflow; no repo-ID variable required.
- Run the workflow manually with operation `collect-publish` and the zero-cost confirmation only after admission. No new Databricks compute. Record the immutable release ID, tag and receipt SHA-256; never overwrite existing assets.

For ChatGPT-local retrieval, stage one pinned asset at a time, materialize and verify its bytes privately, then delete the temporary artifact before staging the next. Canonical custody is Releases, not Actions artifacts. Follow the source guide for verified reconstruction and actual V9B profiling.

Current setup status: workflow installed; no live release or checkpoint transfer yet. Keep the gates closed until evidence exists.
