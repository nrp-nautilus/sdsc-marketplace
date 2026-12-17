# Guiding a User Through NRP GitLab Setup

Read this when the user wants to build images in NRP GitLab (or push them to
NRP's registry) and has not set it up, or asks to connect their namespace to
GitLab. Clone addresses and the SSH port were checked against
gitlab.nrp-nautilus.io on 2026-11-24, the sign-in options on 2026-12-17; the steps for the GitLab agent
follow https://nrp.ai/documentation/userdocs/development/k8s-integration/ of
that day.

## Contents

- How to guide
- 1. Account
- 2. Project
- 3. Push access from the user's machine
- 4. Push the code
- 5. Private project: let pods pull the image
- 6. Docker on the user's machine: log in to NRP's registry
- 7. Optional: connect the namespace (GitLab agent for Kubernetes)

## How to guide

- One step at a time. Say what the step is for, then wait until the user says
  it is done.
- Say **where** each step happens, every time: a web page (give its full URL
  or the exact menu path), or the user's terminal. For a terminal step, give a
  `cd` to the absolute path of the folder first, or use absolute paths, so the
  command works whatever folder the terminal is in.
- The user types every password and token themselves, in the browser or at a
  terminal prompt that hides it. Never ask for one in the chat, never put one
  in a command line you write, a file or a manifest.
- Check each step yourself before going on, where you can (the checks below).
  If a check fails, fix that step before the next one.
- If a step still fails after one fix, or the screens do not match this guide
  (GitLab changes its menus), stop guessing and give the user the NRP docs page
  for that step: https://nrp.ai/documentation/userdocs/development/gitlab/
  (account, project, CI, registry),
  https://nrp.ai/documentation/userdocs/development/private-repos/ (private
  projects and pull secrets),
  https://nrp.ai/documentation/userdocs/development/k8s-integration/ (the GitLab
  agent). If the docs do not settle it, NRP support: https://nrp.ai/contact/.
  Meanwhile, if the dependencies install in a minute or two, the run can go
  ahead with a stock image and an install at start.
- Do only the steps the user needs. Building one image needs steps 1 to 4;
  step 5 only for a private project, step 6 only for docker, step 7 only if
  they want CI to deploy.

## 1. Account

In the browser: https://gitlab.nrp-nautilus.io. On 2026-12-17 the sign-in page
offered **Authentik** (the nrp.ai account, the same CILogon login as nrp.ai)
next to **GitHub**, **Google** and **GitLab.com**, and no **Register** link.
New users sign in with **Authentik**. The options have been changing, so ask
the user to open the page and tell you which ones it shows, rather than
assuming. If an account is waiting for approval,
or cannot create projects, the user asks in NRP support
(https://nrp.ai/contact/).

## 2. Project

In the browser: https://gitlab.nrp-nautilus.io/projects/new → **Create blank
project**.

- Name it after the code. Leave **Initialize repository with a README**
  unticked when existing code will be pushed into it.
- **Visibility:** *Public* lets every pod pull the image with no setup.
  *Private* keeps code and image private and needs step 5.

Check: the project page opens at `https://gitlab.nrp-nautilus.io/<group>/<project>`.

## 3. Push access from the user's machine

SSH, once per machine:

1. In the user's terminal, see whether a key exists:
   `ls ~/.ssh/id_ed25519.pub`. If not, the user creates one with
   `ssh-keygen -t ed25519` (they choose the passphrase).
2. In the browser: https://gitlab.nrp-nautilus.io/-/user_settings/ssh_keys →
   **Add new key**, and paste the contents of `~/.ssh/id_ed25519.pub` (the
   `.pub` file only, never the private key).
3. Check, in the terminal: `ssh -p 30622 -T git@gitlab-ssh.nrp-nautilus.io`
   prints `Welcome to GitLab, @<username>!`.

NRP's SSH address is **`gitlab-ssh.nrp-nautilus.io`, port 30622**, not the web
address. Clone URLs look like
`ssh://git@gitlab-ssh.nrp-nautilus.io:30622/<group>/<project>.git`; the
project's **Code → Clone** button shows the exact one.

Without SSH: the HTTPS URL `https://gitlab.nrp-nautilus.io/<group>/<project>.git`
with a personal access token (step 6 shows where to make one; scope
`write_repository`) typed at git's password prompt.

## 4. Push the code

In the user's terminal, in the code's folder (`cd` to its absolute path first):

```bash
git init -b main                 # only if it is not a git repository yet
git remote add origin ssh://git@gitlab-ssh.nrp-nautilus.io:30622/<group>/<project>.git
git add -A && git commit -m "Code for NRP"
git push -u origin main
```

Before `git add -A`, check what it would add (`git status`) and leave data,
results, virtual environments and credentials out (`.gitignore`). If the
folder already has a remote named `origin`, use another name, such as `nrp`.

Check: `git ls-remote origin` lists `refs/heads/main`.

Then add the `Dockerfile` and `.gitlab-ci.yml` and push again
(`references/images.md`, "Build in NRP GitLab CI").

## 5. Private project: let pods pull the image

1. In the browser, in the project: **Settings → Repository → Deploy tokens**
   → **Add token**, scope `read_registry`. GitLab shows a username (like
   `gitlab+deploy-token-123`) and the token once.
2. In the user's terminal (the token is typed at a hidden prompt):

   ```bash
   read -rs REGISTRY_TOKEN
   kubectl -n <namespace> create secret docker-registry regcred --docker-server=gitlab-registry.nrp-nautilus.io/<group>/<project> --docker-username=<deploy token username> --docker-password="$REGISTRY_TOKEN"
   unset REGISTRY_TOKEN
   ```

3. Check: `kubectl -n <namespace> get secret regcred` shows it (do not print
   its contents). The Job names it under `imagePullSecrets`.

## 6. Docker on the user's machine: log in to NRP's registry

Only to push images built with local docker to `gitlab-registry.nrp-nautilus.io`.
The image goes into a project, so steps 1 and 2 come first.

1. In the browser: https://gitlab.nrp-nautilus.io/-/user_settings/personal_access_tokens
   → **Add new token**, scopes `read_registry` and `write_registry`, an expiry
   date. GitLab shows the token once.
2. In the user's terminal: `docker login gitlab-registry.nrp-nautilus.io -u <gitlab username>`.
   Docker asks for the password without showing it; the user pastes the token.
3. Build and push (`references/images.md`, "Build with docker on the user's
   machine"). Check: the image appears in the project under
   **Deploy → Container Registry**.

## 7. Optional: connect the namespace (GitLab agent for Kubernetes)

Not needed to build, store or pull images. It lets the project's CI jobs run
`kubectl` in the namespace, for example to roll out each new image. Offer it
only when the user wants that. Anyone who can run a pipeline in an authorized
project can then change the namespace, so only trusted projects, and the
branches that deploy should be protected.

Needs: someone who can create RoleBindings in the namespace (a namespace
admin), `helm` on the user's machine, and a name for the agent (`<agent-name>`).
Who does what:

1. **Agent:** in the project, create `.gitlab/agents/<agent-name>/config.yaml`
   on the default branch, commit and push:

   ```yaml
   ci_access:
     projects:
       - id: <group>/<project>
   ```

2. **User, in the browser:** in the project, **Operate → Kubernetes clusters**
   → **Connect a cluster** → select `<agent-name>` → **Register**. GitLab shows
   the agent token once, and a `helm` command: the user tells you the version in
   its `--set image.tag=...`, not the token.
3. **User, in the terminal** (token at a hidden prompt):

   ```bash
   read -rs AGENT_TOKEN
   printf %s "$AGENT_TOKEN" | kubectl -n <namespace> create secret generic gitlab-agent-token --from-file=token=/dev/stdin
   unset AGENT_TOKEN
   ```

4. **Agent:** install the agent with the settings from the docs page, never the
   command GitLab shows (it asks for `cluster-admin`, which Nautilus refuses).
   Show the commands and run them once the user agrees:

   ```bash
   helm repo add gitlab https://charts.gitlab.io
   helm repo update
   helm upgrade --install <agent-name> gitlab/gitlab-agent --namespace <namespace> --set image.tag=<version> --set config.kasAddress=wss://gitlab.nrp-nautilus.io/-/kubernetes-agent/ --set config.secretName=gitlab-agent-token --set rbac.create=false --set config.operational_container_scanning.enabled=false --set serviceAccount.name=<agent-name>-gitlab-agent --set replicas=1 --set resources.requests.cpu=100m --set resources.requests.memory=128Mi --set resources.limits.cpu=1 --set resources.limits.memory=256Mi
   kubectl -n <namespace> create rolebinding <agent-name>-gitlab-agent --clusterrole=admin --serviceaccount=<namespace>:<agent-name>-gitlab-agent
   ```

5. Check: `kubectl -n <namespace> get pods` shows the agent pod Running, and
   the user sees it as **Connected** under Operate → Kubernetes clusters.
6. **Agent:** a CI job uses it with `kubectl config use-context <group>/<project>:<agent-name>`
   in an image that has kubectl (the docs use `alpine/k8s:1.34.12` with
   `entrypoint: [""]`).

Do not use the older certificate-based connection: GitLab deprecated it.
