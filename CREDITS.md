# Credits

The skills in `plugins/nrp-nautilus` are by Daniel Diaz (UCSD; GitHub `ddiaz006`), San Diego Supercomputer
Center and National Research Platform. Licensed Apache-2.0: see [LICENSE](LICENSE).

## `nrp` and `kubernetes`

First published in the `hpc-skills` subtree of
[genesis-skills](https://github.com/ddiaz006/genesis-skills/tree/skill/nrp-kubernetes) (commit `e429ed6`),
licensed Apache-2.0, and proposed upstream in
[AI-ModCon/genesis-skills#30](https://github.com/AI-ModCon/genesis-skills/pull/30). This repository is where they
are maintained.

The `nrp` skill summarizes the public NRP user documentation (https://nrp.ai/documentation/) and the 7NRP
tutorial materials (https://github.com/nrp-nautilus/7nrp). Gatekeeper constraints were checked against the live
Nautilus cluster in October 2026; `validation/nrp-admission/` holds dated transcripts of those checks.

## `nrp-run`, `nrp-llm` and `nrp-deploy-jupyterhub`

Written from the NRP documentation pages each skill links. Two files are copied unchanged from that
documentation, apart from the comment lines at their top:

- `nrp-run/assets/templates/gitlab-ci-kaniko.yml`, from https://nrp.ai/documentation/userdocs/development/gitlab/
  (step 3), copied 2026-11-24.
- `nrp-deploy-jupyterhub/assets/values.yaml`, from https://nrp.ai/documentation/userdocs/jupyter/values/, copied
  2026-11-24.
