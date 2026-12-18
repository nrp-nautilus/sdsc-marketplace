---
name: nrp-deploy-jupyterhub
description: >-
  Deploy and run your own JupyterHub on NRP Nautilus for a class, lab, workshop
  or research group, with the Zero to JupyterHub Helm chart. Use when the user
  wants their own JupyterHub, a hub for a course, custom notebook images or
  profiles for a group, shared storage for a class, or is fixing an existing
  NRP JupyterHub (CILogon login, allowed_idps, culling, images, volumes). Not
  for using NRP's hosted JupyterHub (jupyterhub-west), which needs no deployment.
compatibility: Requires kubectl and helm on the local machine, admin rights in an NRP namespace, and the nrp skill installed next to this one.
metadata:
  version: "1.0"
  system: nautilus
  facility: nrp
  scheduler: kubernetes
  checked: "2026-11-24"
allowed-tools: Bash(kubectl get *) Bash(kubectl describe *) Bash(kubectl logs *) Bash(kubectl config *) Bash(helm list *) Bash(helm status *) Read(/${CLAUDE_SKILL_DIR}/**)
---

# Your own JupyterHub on NRP

Sources: https://nrp.ai/documentation/userdocs/jupyter/jupyterhub/ and its
values template https://nrp.ai/documentation/userdocs/jupyter/values/ (the
template is copied to `assets/values.yaml`). Load the `nrp`
skill first: its hard rules apply to the hub and to every user pod.

First ask whether the user needs a hub of their own. NRP's hosted JupyterHub,
https://jupyterhub-west.nrp-nautilus.io, needs no deployment. A hub of their
own is for a class or group that needs its own images, its own sign-in list,
shared storage or more resources.

## Hard rules

1. **Culling on, idle timeout at most 6 hours** (`cull.enabled: true`,
   `cull.timeout` ≤ 21600). A hub without culling is against NRP policy. The
   template has 3600.
2. **Sign-in restricted** with `allowed_idps` (the institutions, each with its
   `allowed_domains`) or `allowed_users`. Never a hub anyone can sign in to:
   NRP can lock the namespace.
3. **Keep the template's NRP settings**: Services `ClusterIP`; the image
   pre-puller (`prePuller.hook`, `prePuller.continuous`) off, because NRP
   rejects DaemonSets; `scheduling.userScheduler` and `userPlaceholder` off.
4. **User pods follow the resource rules**: `singleuser.cpu.guarantee` equal
   (or within 20%) to `cpu.limit`, the same for memory, as the template does.
   GPUs only in the profiles that use them.
5. **Hub and proxy are Deployments.** NRP deletes Deployments after 2 weeks
   unless the namespace has an exception: the user asks NRP support
   (https://nrp.ai/contact/) for one before relying on the hub.
6. **Secrets stay out of git and the chat**: the CILogon client secret and the
   proxy token go in a separate `secret-values.yaml` that the user fills in and
   that `.gitignore` lists.

## Deploy, step by step

Say for each step where it happens (a web page, or the user's terminal with a
`cd` to the config folder's absolute path first) and who does it.

1. **Name.** The hub will live at `https://<name>.nrp-nautilus.io`.
2. **Namespace.** The user must be an admin of it (namespace admins are listed
   at https://nrp.ai/namespaces). A new one is requested there too.
3. **CILogon client (user, browser):** https://cilogon.org/oauth2/register.
   Callback URL `https://<name>.nrp-nautilus.io/hub/oauth_callback`, client
   type *Confidential*, scopes `org.cilogon.userinfo,openid,profile,email`,
   refresh tokens *No*. The user keeps the client ID and secret.
4. **Values (agent, in a config folder the user picks, ideally a git
   repository):**
   - Copy `assets/values.yaml` to `config.yaml` and delete its `client_id`,
     `client_secret` and `proxy.secretToken` lines.
   - Set the host in `oauth_callback_url`, `ingress.hosts`, `ingress.tls` and
     `httpRoute.hostnames`.
   - Set `admin_users` (in both places the template has it) to the people who
     run the hub, by the email they sign in with.
   - Set `allowed_idps`: each institution's EntityID from
     https://cilogon.org/idplist/ with its `allowed_domains`. Or set
     `allowed_users`.
   - The docs ask hub owners to add the NRP admins listed on the docs page as
     `admin_users`, and to include UCSD in `allowed_idps` so they can sign in
     to help. Offer it; the user decides.
   - Write `secret-values.yaml` with placeholders and add it to `.gitignore`:

     ```yaml
     hub:
       config:
         CILogonOAuthenticator:
           client_id: "<client ID from CILogon>"
           client_secret: "<client secret from CILogon>"
     proxy:
       secretToken: "<run openssl rand -hex 32 and paste the output>"
     ```

     Keep the quotes: the file must stay valid YAML. The user fills it in
     with an editor. Do not read it back.
5. **Chart version.** The docs name chart `3.3.7`, but that version
   rejects the template's `httpRoute` section ("additional properties
   'httpRoute' not allowed"); 4.3.0 and later accept it (4.4.5 was newest).
   For a new hub use the newest 4.x. For an existing 3.x hub, either drop the
   `httpRoute` section or read the chart's 4.0 upgrade notes first.
6. **Check before installing (agent):**

   ```bash
   helm template jhub https://jupyterhub.github.io/helm-chart/jupyterhub-<version>.tgz --namespace <namespace> --values config.yaml > rendered.yaml
   python3 ../nrp/scripts/nrp_preflight.py rendered.yaml
   kubectl -n <namespace> apply --dry-run=server -f rendered.yaml
   rm rendered.yaml
   ```

   (`../nrp/scripts/` is the `nrp` skill's folder, next to this one.) Without
   `secret-values.yaml` the render holds no secret of the user's. Fix every
   `BLOCK` and denial.
7. **Install (agent, once the user agrees):**

   ```bash
   helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/
   helm repo update
   helm upgrade --cleanup-on-fail --install jhub jupyterhub/jupyterhub --namespace <namespace> --version=<version> --values config.yaml --values secret-values.yaml
   ```

8. **Verify:** `kubectl -n <namespace> get pods` shows `hub-...` and
   `proxy-...` Running; the user signs in at `https://<name>.nrp-nautilus.io`;
   culling runs: `kubectl -n <namespace> logs deployment/hub | grep -i cull`
   (the chart names the Deployment `hub`).

## Customizing

- **Images:** add entries to `singleuser.profileList` with
  `kubespawner_override.image_spec`, pinned to a tag. An image of one's own
  must contain `jupyterhub` and `jupyterlab` (or `notebook`); start from a
  `quay.io/jupyter/*` image or an NRP scientific image. Building it: the
  `nrp-run` skill (`nrp-run/references/images.md`).
- **NRP's PyTorch image:** `gitlab-registry.nrp-nautilus.io/nrp/scientific-images/python`,
  Jupyter's `pytorch-notebook` with common ML packages added. Pin a release tag:
  `v1.6.0` for CPU profiles, `cuda-v1.6.0` for GPU profiles. The GPU image is
  about 15 GB, so the first server on each node starts slowly. Other tags:
  https://gitlab.nrp-nautilus.io/nrp/scientific-images/python/container_registry.
- **Home volumes:** one `rook-ceph-block` PVC per user (`storage.capacity`,
  5Gi in the template). Keep `singleuser.extraNodeAffinity` on the region of
  the storage class (the template pins `us-west` for `rook-ceph-block`).
- **Shared folder for a class:** a `ReadWriteMany` CephFS PVC
  (`rook-cephfs`), mounted through `storage.extraVolumes` and
  `extraVolumeMounts`. A `ReadWriteOnce` block volume cannot be shared.
- **Conda environments that persist:** `nb_conda_kernels` in the image and an
  `envs_dirs` entry under the home folder in `~/.condarc`. Not on CephFS: the
  `nrp` skill forbids conda and pip installs there.
- **Redeploy on every push:** keep `config.yaml` in NRP GitLab and connect
  the namespace with the GitLab agent for Kubernetes (`nrp-run` skill,
  `nrp-run/references/gitlab-setup.md`, step 7). `secret-values.yaml` then lives in a
  Kubernetes Secret or a protected CI variable, never in the repository.

## Gotchas

| Symptom | Cause and fix |
|---|---|
| `additional properties 'httpRoute' not allowed` | Chart older than 4.3.0. Use a newer chart or drop `httpRoute` |
| Some people cannot sign in, others can | Their institution is not in `allowed_idps`, or its domain is not in `allowed_domains`. With `username_claim: email`, an identity provider that releases no email (ORCID, for example) cannot sign in |
| The hub is gone after two weeks | No Deployment exception for the namespace (hard rule 5) |
| A user server stays `Pending` | Not enough of the requested resource free, or a GPU type the namespace has no quota for. `kubectl describe pod jupyter-<user>` |
| Servers never stop | Culling off or `timeout` too large: fix it; it is required |
| The hub answers at `<name>.nrp-nautilus.io:50443` but not without the port | NRP is moving from Ingress to Gateway API (HTTPRoute on ports 50080/50443). The docs say to keep the template's Ingress enabled until the move is finished |

## Docs

- Deploy JupyterHub: https://nrp.ai/documentation/userdocs/jupyter/jupyterhub/
- Values template: https://nrp.ai/documentation/userdocs/jupyter/values/
- Zero to JupyterHub: https://z2jh.jupyter.org/
