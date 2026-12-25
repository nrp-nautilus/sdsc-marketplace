# Changelog

Dates of checks and NRP changes live here, not in the skills. Each skill's header keeps one `checked:` date.

## nrp-nautilus 0.3.1

`nrp` says where to look for topics the skills do not cover: `llms.txt` first, then a search of `llms-full.txt`,
and Context7 only where the agent already has it. `nrp-llm` points to `llms.txt`.

## nrp-nautilus 0.3.0

Skills `nrp-run`, `nrp-llm` and `nrp-deploy-jupyterhub`; the preflight script and the Claude Code hook; tests and
admission transcripts.

Facts the skills rely on, and when they were checked:

- 2026-10: request bodies over 4 MiB failed with HTTP 500 and an empty body on most managed LLMs.
- 2026-11-07: NRP turned off API tokens on the `default` ServiceAccount in user namespaces.
- 2026-11-13: the thinking switches in `nrp-llm` worked on the models named there.
- 2026-11-15: admission behaviour checked with server-side dry runs (`validation/nrp-admission/`); GH200 taint key
  `nautilus.io/hardware`; in the week before, about 2,100 pods were created an hour and 57% of finished pods ran
  under a minute; ConfigMaps in user namespaces held 2.8 GiB of a 6 GiB etcd.
- 2026-11-24: skills compared with the NRP docs and llms.txt; `kubectl cp` limited to a couple of MB; ephemeral
  storage default checked (limit 50Gi, request 0); Ingress page and namespaces checked; the JupyterHub values
  template and the GitLab kaniko template copied; Zero to JupyterHub chart 3.3.7 rejects `httpRoute`, 4.3.0 and
  later accept it.
- 2026-11-24: the GitLab CI image build run end to end once (agent study).
- 2026-12-17: GitLab sign-in page offers Authentik, GitHub, Google and GitLab.com, no Register link; fair-use
  limits re-read; the `kimi` model retired.

## nrp-nautilus 0.2.0

Skills `nrp` and `kubernetes`.
