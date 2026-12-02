# tenant-timestone

Your slice of the 2143 cloud platform. You deploy by pushing to this repository:
Argo CD watches `main` and applies what it finds. Secrets live in OpenBao. The
platform side of the tenant lives in
[2143-Labs/cloud-argo](https://github.com/2143-Labs/cloud-argo)
(`tenants/timestone.yaml`, `docs/tenancy.md`).

## How it works

Push to `main` and Argo CD deploys everything under `deploy/` in this repository,
subdirectories included, within about three minutes. There is nothing to run and
nothing to install.

- Namespaces are files there too: a `Namespace` object named
  `t-timestone-<name>` (lowercase, at most 5 namespaces in total). See
  `deploy/namespace.yaml` for the first one.
- Any object without `metadata.namespace` lands in `t-timestone-web`.
- Removing a file deletes the object it described. Namespaces are the exception:
  removing a `Namespace` file never deletes the namespace or its data (see
  [Namespaces](#more-namespaces)).
- Helm charts and manifests from other repositories are deployed by putting an
  Argo CD `Application` in `deploy/`, with `metadata.namespace: t-timestone-argo`
  and `spec.project: timestone`. Argo only accepts repositories on your slice's
  list (this one by default); ask the platform owner to add others.
- Statuses and pod logs are in the Argo CD UI, Application `root`. Secrets are in
  OpenBao. Neither needs a VPN, and deploying never needs kubectl.

## Getting access

- A Pocket ID account at <https://au.2143.me> in the group `tenant-timestone-admin`.
  Nothing else is per person, and it can take up to five minutes before a new
  member is fully in.
- Sign in to Argo CD at <https://argo.cloud.2143.me> with Pocket ID (project
  `timestone`).
- Sign in to OpenBao at <https://bao.cloud.2143.me/ui/> with Pocket ID (namespace
  `t-timestone`, method OIDC, role `tenant`).
- Push access to this GitHub repository comes from the platform owner.

## Deploying

Commit files under `deploy/` and push to `main`. This repository is public: never
commit secrets here, put them in OpenBao.

### A web app

`deploy/web.yaml`: a Deployment, a Service and an HTTPRoute for one app in
`t-timestone-web`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: t-timestone-web
spec:
  replicas: 1
  selector:
    matchLabels: {app: app}
  template:
    metadata:
      labels: {app: app}
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        runAsGroup: 65532
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: app
          image: registry.k8s.io/pause:3.10   # your image, listening on 8080
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: app
  namespace: t-timestone-web
spec:
  selector: {app: app}
  ports:
    - port: 80
      targetPort: 8080
---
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

Pods are refused unless every container is Pod Security `restricted`: set
`runAsNonRoot: true`, `allowPrivilegeEscalation: false`,
`capabilities: {drop: [ALL]}` and `seccompProfile: {type: RuntimeDefault}`, at pod
or container level.

### A Helm chart

`deploy/chart.yaml`: an Application in `t-timestone-argo` that installs a chart
into `t-timestone-web`. The same shape deploys a path in another repository,
using `path` instead of `chart`. The chart repository (or other repository) must
first be added to your slice by the platform owner (`repos` in
`tenants/timestone.yaml` in cloud-argo); until then Argo refuses the Application.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: chart
  namespace: t-timestone-argo
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: timestone
  source:
    repoURL: "<chart-repository-url>"
    chart: <chart-name>
    targetRevision: <chart-version>
    helm:
      valuesObject:
        replicas: 1
  destination:
    server: https://kubernetes.default.svc
    namespace: t-timestone-web
  syncPolicy:
    automated: {prune: true, selfHeal: true}
    retry: {limit: 5, refresh: true}
```

The finalizer makes removing this file delete what the Application installed;
without it the installed objects stay behind. `retry.refresh` makes a failed sync
retry with your latest commit, so a fix you push is picked up within minutes.

### More namespaces

Add a `Namespace` file under `deploy/` named `t-timestone-<name>`. Put the
workloads for that namespace in their own directory (say `apps/worker/`) and
deploy it with an Application in `deploy/` whose destination is the new namespace:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: t-timestone-worker
  annotations:
    argocd.argoproj.io/sync-options: Prune=false
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: worker
  namespace: t-timestone-argo
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: timestone
  source:
    repoURL: https://github.com/2143-Labs/tenant-timestone.git
    targetRevision: main
    path: apps/worker
  destination:
    server: https://kubernetes.default.svc
    namespace: t-timestone-worker
  syncPolicy:
    automated: {prune: true, selfHeal: true}
    retry: {limit: 5, refresh: true}
```

Do not put workloads for a brand-new namespace directly in `deploy/` in the same
push that creates it: Argo checks every object before it creates anything, your
account has no rights yet in a namespace that does not exist, and the whole sync
is refused. (Workloads for `t-timestone-web` in `deploy/` are fine.)

Removing a `Namespace` file does not delete the namespace: the platform owns
namespaces and Argo CD never removes them, so your data is never lost to a
stray commit. To delete one, ask the platform owner, or run
`kubectl delete ns t-timestone-<name>` with the optional kubectl access below.

Argo syncs as your tenant's deployer account, with the same rights you have in
your namespaces. It cannot create NetworkPolicies, ResourceQuotas, LimitRanges,
Roles or RoleBindings.

## Secrets

Store secrets in OpenBao under `kv/`, for example `kv/app` with the keys you need.
Reference them from a workload with an ExternalSecret against the SecretStore
`openbao`, which exists in every namespace you create:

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

## Private registry (if your slice has one)

Some slices have a private registry at `registry.timestone.cloud.2143.me`. Its
push and pull credentials are in OpenBao at `kv/registry`, with the keys `registry`,
`pushUser`, `pushPassword`, `pullUser` and `pullPassword`.

Pulling needs a pull Secret in every namespace that pulls images. Nothing creates
it for you: commit an ExternalSecret such as `deploy/registry-pull.yaml`, with
`metadata.namespace` set to that namespace. One file per namespace, each producing
the Secret `registry-pull` in its own namespace.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: registry-pull
  namespace: t-timestone-web
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: openbao
    kind: SecretStore
  target:
    name: registry-pull
    creationPolicy: Owner
    template:
      type: kubernetes.io/dockerconfigjson
      engineVersion: v2
      data:
        .dockerconfigjson: '{"auths":{"registry.timestone.cloud.2143.me":{"auth":"{{ printf "%s:%s" .user .password | b64enc }}"}}}'
  data:
    - secretKey: user
      remoteRef:
        key: registry
        property: pullUser
    - secretKey: password
      remoteRef:
        key: registry
        property: pullPassword
```

Then reference it from the pod spec:

```yaml
spec:
  template:
    spec:
      imagePullSecrets: [{name: registry-pull}]
      containers:
        - name: app
          image: registry.timestone.cloud.2143.me/app:1.0.0
```

For CI, copy `pushUser` and `pushPassword` into GitHub Actions secrets and log in
with `--password-stdin`.

## What you have

The commands mentioned below run in the optional kubectl shell in the last section.

|Thing|Value|
|---|---|
|Namespaces|Named `t-timestone-<name>` (lowercase), up to 5 including `t-timestone-argo`. Declare each one as a `Namespace` object under `deploy/` (see [More namespaces](#more-namespaces)). Removing the file never deletes the namespace; deleting a namespace deletes everything in it.|
|Quota|One budget shared across all your namespaces. See it with `kubectl describe resourcequota` and `kubectl describe limitrange` in any of them.|
|Bandwidth|Some slices cap each pod's bandwidth. `kubectl describe pod <name>` shows the cap as the `kubernetes.io/ingress-bandwidth` and `egress-bandwidth` annotations; no annotations means no cap.|
|Argo CD Applications|namespace `t-timestone-argo`, project `timestone`|
|Public hostnames|`*.timestone.cloud.2143.me` (Gateway `t-timestone` in namespace `traefik`, wildcard certificate already issued)|
|Secrets|OpenBao namespace `t-timestone`, KV mount `kv`; read them with an ExternalSecret against the SecretStore `openbao`, which exists in every namespace you create|
|Storage|StorageClass `local-path`: a directory on one node, not replicated, and deleted with its namespace. Back up anything you cannot lose. CloudNativePG is not available in tenant namespaces yet.|

Every pod runs under gVisor with Pod Security `restricted`. Pods can reach the
internet and each other, not the Kubernetes API, the nodes or other tenants.
Services are ClusterIP only; expose things through an HTTPRoute.

The platform owns the baseline objects in each namespace (the default-deny and
allow NetworkPolicies, the LimitRange, the `eso` ServiceAccount, the `openbao`
SecretStore and the `openbao-ca` ConfigMap): you can read them, not change them.
You also cannot create NetworkPolicies, cert-manager objects, EndpointSlices or
SecretStores.

## Optional: kubectl for debugging

You do not need this to deploy. It helps when you want a shell view of a pod, and
it is the only way to create Roles and RoleBindings, which Argo CD cannot apply
(Argo CD 3.5.2, argo-cd #29436).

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
kubectl config set-context --current --namespace t-timestone-web
```

`kubectl get ns` lists your namespaces. `export` only lasts for this shell. To
keep it: if you have no `~/.kube/config`, save the file as `~/.kube/config`
instead of `cloud.yaml`; otherwise add the `export` line to your shell's startup
file.
