# tenant-timestone

Kubernetes manifests for the **timestone** tenant on the 2143 cloud platform. Argo CD
deploys from this repository; the platform side of the tenant lives in
[2143-Labs/cloud-argo](https://github.com/2143-Labs/cloud-argo)
(`tenants/timestone.yaml`, `docs/tenancy.md`).

## Getting access

Access follows from the Pocket ID group `tenant-timestone-admin`; nothing else is
per person. You need a Pocket ID account at <https://au.2143.me> in that group.
After you are added, it can take up to five minutes before the tailnet lets you in.

### 1. Install the tools

**macOS** (Homebrew):

```bash
brew install kubectl kubelogin
```

Then Tailscale, one of:

- **You already use the Tailscale app:** keep it. Option-click its menu-bar icon,
  open **Debug**, then under **Custom Login Server** choose **Add Account…**, enter
  `https://net.cloud.2143.me` and sign in with Pocket ID. Your own tailnet stays
  in the app as a second account to switch back to. Skip step 2.
- **You do not:** use Homebrew's command-line Tailscale.

  ```bash
  brew install tailscale
  sudo brew services start tailscale
  ```

**NixOS** (in `configuration.nix`, then rebuild):

```nix
services.tailscale.enable = true;
environment.systemPackages = with pkgs; [ kubectl kubelogin-oidc ];
```

**Anything else:** Tailscale from <https://tailscale.com/download>, `kubectl` from
<https://kubernetes.io/docs/tasks/tools/>, and kubelogin from
<https://github.com/int128/kubelogin#setup> (`kubectl krew install oidc-login` works everywhere).

### 2. Join the platform tailnet

```bash
sudo tailscale up --login-server https://net.cloud.2143.me
```

Open the link it prints and sign in with Pocket ID. Keep Tailscale's DNS on (the
default): `kube.cloud.2143.me` only resolves inside this tailnet.

While you are connected, **all** DNS on your machine goes through the tailnet (to
1.1.1.1), and any other tailnet you use is switched off; Tailscale runs one at a time.
`sudo tailscale down` disconnects and puts both back. The tailnet reaches the
Kubernetes API and nothing else.

### 3. Get the kubeconfig and sign in

```bash
mkdir -p ~/.kube
curl -fsSLo ~/.kube/cloud.yaml https://raw.githubusercontent.com/2143-Labs/cloud-argo/main/docs/kubeconfig.yaml
export KUBECONFIG=~/.kube/cloud.yaml
kubectl get ns          # opens a browser for Pocket ID; rerun if it times out
kubectl auth whoami     # shows the group oidc:tenant-timestone-admin
```

`kubectl get ns` lists your namespaces. If the list is empty, create one:
`kubectl create ns t-timestone-web`. Then make it the default:
`kubectl config set-context --current --namespace t-timestone-web`.

`export` only lasts for this shell. To keep it: if you have no `~/.kube/config`, save
the file as `~/.kube/config` instead of `cloud.yaml`; otherwise add the `export` line
to your shell's startup file.

### 4. Web UIs, both through Pocket ID

- Argo CD: <https://argo.cloud.2143.me>, project `timestone`.
- OpenBao: <https://bao.cloud.2143.me/ui/>, namespace `t-timestone`, method OIDC,
  role `tenant`. Store secrets under `kv/`.

## What you have

|Thing|Value|
|---|---|
|Namespaces|Yours are named `t-timestone-<name>` (lowercase), up to 5. `kubectl get ns` lists them, `kubectl create ns t-timestone-<name>` adds one, and `kubectl delete ns` removes one and everything in it.|
|Quota|One budget shared across all your namespaces. See it with `kubectl describe resourcequota` and `kubectl describe limitrange` in any of them.|
|Bandwidth|Some slices cap each pod's bandwidth. `kubectl describe pod <name>` shows the cap as the `kubernetes.io/ingress-bandwidth` and `egress-bandwidth` annotations; no annotations means no cap.|
|Argo CD Applications|namespace `t-timestone-argo`, project `timestone`|
|Public hostnames|`*.timestone.cloud.2143.me` (Gateway `t-timestone` in namespace `traefik`, wildcard certificate already issued)|
|Secrets|OpenBao namespace `t-timestone`, KV mount `kv`; read them with an ExternalSecret against the SecretStore `openbao`, which exists in every namespace you create|
|Storage|StorageClass `local-path`: a directory on one node, not replicated, and deleted with its namespace. Back up anything you cannot lose. CloudNativePG is not available in tenant namespaces yet.|

Every pod runs under gVisor with Pod Security `restricted`: each container must
set `runAsNonRoot: true`, `allowPrivilegeEscalation: false`,
`capabilities: {drop: [ALL]}` and `seccompProfile: {type: RuntimeDefault}`
(pod or container level), or the pod is refused. Pods can
reach the internet and each other, not the Kubernetes API, the nodes or other
tenants. Services are ClusterIP only; expose things through an HTTPRoute.

The platform owns the baseline objects in each namespace (the default-deny and
allow NetworkPolicies, the LimitRange, the `eso` ServiceAccount, the
`openbao` SecretStore and the `openbao-ca` ConfigMap): you can read them, not
change them. You also cannot create NetworkPolicies, cert-manager objects,
EndpointSlices or SecretStores.

## Deploying

Create an Application in `t-timestone-argo` that points at a path in this repository.
The destination namespace must exist first (`kubectl create ns t-timestone-web`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web
  namespace: t-timestone-argo
spec:
  project: timestone
  source:
    repoURL: https://github.com/2143-Labs/tenant-timestone.git
    targetRevision: main
    path: web
  destination:
    server: https://kubernetes.default.svc
    namespace: t-timestone-web
  syncPolicy:
    automated: {prune: true, selfHeal: true}
```

Argo syncs as your tenant's deployer account, with the same rights you have in
your namespaces. It cannot create Roles, RoleBindings, NetworkPolicies,
ResourceQuotas or LimitRanges; create Roles and RoleBindings with `kubectl`
instead.

Route a hostname to a Service with an HTTPRoute:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app
  namespace: t-timestone-web
spec:
  parentRefs:
    - {group: gateway.networking.k8s.io, kind: Gateway, name: t-timestone, namespace: traefik}
  hostnames: [app.timestone.cloud.2143.me]
  rules:
    - backendRefs: [{name: app, port: 80}]
```

Read a secret you stored in OpenBao at `kv/app` (keys `password`, ...):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app
  namespace: t-timestone-web
spec:
  refreshInterval: 1h
  secretStoreRef: {kind: SecretStore, name: openbao}
  target: {name: app}
  dataFrom:
    - extract: {key: app}
```

This repository is public: never commit secrets here, put them in OpenBao.
