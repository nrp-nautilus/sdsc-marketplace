# Exposing Services on NRP

Source: https://nrp.ai/documentation/userdocs/running/ingress/ (read
2026-11-24). Namespaces named below were checked on the cluster that day.

---

## What is allowed

| Want | Use |
|---|---|
| An HTTP(S) service on the internet | Service (`ClusterIP`) + Ingress with `ingressClassName: haproxy`, host `<name>.nrp-nautilus.io` |
| Your own domain | The same Ingress with a TLS Secret, or a cert-manager `Issuer` + `Certificate` (Let's Encrypt) |
| Pods in other namespaces to connect | A NetworkPolicy in your namespace (below) |
| A non-HTTP TCP port from outside | Not by default: ask in NRP support first |
| `LoadBalancer` or `NodePort` Service | Rejected for user namespaces (server dry run, 2026-11-15). Public VIPs are assigned by NRP admins: ask in NRP support |

Ingress annotations: only `haproxy-ingress.github.io/...` or
`ingress.kubernetes.io/...` keys (HAProxy Ingress:
https://haproxy-ingress.github.io/docs/configuration/keys/). **Never**
`haproxy.org/...` annotations.

## Service and Ingress

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-svc
spec:
  type: ClusterIP
  selector: {app: my-app}            # matches the pods' labels
  ports:
  - {port: 8080, targetPort: 80, protocol: TCP}
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  ingressClassName: haproxy
  rules:
  - host: my-service.nrp-nautilus.io
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: {name: my-svc, port: {number: 8080}}
  tls:
  - hosts: [my-service.nrp-nautilus.io]
```

Any free `<name>.nrp-nautilus.io` works. Test before the Ingress with `kubectl port-forward service/my-svc 8080:8080`
and `curl http://localhost:8080/`.

**Own domain:** a CNAME to `nrp-nautilus.io` (all regions) or
`east.nrp-nautilus.io`, and `secretName: <tls-secret>` under `tls`. The TLS
Secret either comes from the user (`kubernetes.io/tls`, created by them), or
cert-manager issues it: an `Issuer` with an ACME `http01` solver using
`class: haproxy`, then a `Certificate` naming the domain and the Secret. Check
with `kubectl get certificate -o wide`; debug with `kubectl describe
certificate` and `kubectl describe order`. The docs page has both manifests.

A service that runs for weeks is a Deployment, and NRP deletes Deployments
after 2 weeks unless the namespace has an exception: ask in NRP support for
one before relying on it.

## Connections from other namespaces

Every namespace is isolated. Pods accept connections from their own
namespace, from the internet through an Ingress, and from platform services
(the ingress controllers, monitoring). From any other namespace the Service
name still resolves, but the connection **times out**. That includes NRP's
own shared services, which run in their own namespaces:

| Client | Its namespace |
|---|---|
| Hosted JupyterHub (jupyterhub-west) | `jupyterlab` |
| Coder workspaces | `coder` |
| Jobs on the shared GitLab runners | `gitlab-ci-kata` |

To let them in, add a NetworkPolicy in **your** namespace. Once a policy
selects a pod, the pod accepts only what policies allow, so keep its own
namespace, the ingress controllers and monitoring in the list:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-app-from-other-namespaces
spec:
  podSelector:
    matchLabels: {app: my-app}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {}                              # this namespace
  - from:
    - namespaceSelector:
        matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: In
          values: [haproxy, envoy-gateway-system, monitoring]   # ingress controllers, Prometheus
  - from:
    - namespaceSelector:
        matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: In
          values: [client-namespace-a, client-namespace-b]
    ports:
    - {port: 80, protocol: TCP}                    # the pod's port (targetPort), not the Service port
```

`namespaceSelector: {}` in the last rule opens the port to every namespace. A
rule without `from` admits everything, the internet included.

**Isolation is not authentication.** Everything a policy admits can connect,
and a policy for a shared service admits every user of that service. A
database, Redis, an API or a notebook server reachable this way needs its own
password, token or client certificate.

When a connection to another namespace times out:

1. From a pod in the client namespace:
   `kubectl exec <client-pod> -- nc -z -w 3 <svc>.<namespace> <port>`. A
   timeout means it is dropped; "connection refused" or an answer means it got
   through.
2. In the destination namespace, `kubectl get networkpolicy`: does a policy
   that selects the pod allow the client namespace on the pod's port?
3. No policy selects the pod: add one as above.
