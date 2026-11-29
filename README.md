# tenant-timestone

Kubernetes manifests for the **timestone** tenant on the 2143 cloud platform. Argo CD
deploys from this repository; the platform side of the tenant lives in
[2143-Labs/cloud-argo](https://github.com/2143-Labs/cloud-argo)
(`tenants/timestone.yaml`, `docs/tenancy.md`).

## What you have

|Thing|Value|
|---|---|
|Workload namespace|`t-timestone-web`|
|Argo CD Applications|namespace `t-timestone-argo`, project `timestone`|
|Access group (Pocket ID)|`tenant-timestone-admin`|
|Public hostnames|`*.timestone.cloud.2143.me` (Gateway `t-timestone` in namespace `traefik`, wildcard certificate already issued)|
|Secrets|OpenBao namespace `t-timestone`, KV mount `kv`; read them with an ExternalSecret against the SecretStore `openbao`|
|Storage|StorageClass `local-path`: a directory on one node, not replicated. Use application-level replication (e.g. CloudNativePG) for anything you cannot lose.|

Every pod runs under gVisor with Pod Security `restricted`. Pods can reach the
internet and each other, not the Kubernetes API, the nodes or other tenants.

## Deploying

Create an Application in `t-timestone-argo` that points at a path in this repository:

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

Route a hostname to a Service with an HTTPRoute in `t-timestone-web`:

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

This repository is public: never commit secrets here, put them in OpenBao.
