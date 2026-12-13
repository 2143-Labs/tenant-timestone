# logs — upload, shipping and review

> Kept at the repository root because Argo CD loads only manifests under `deploy/`; this file
> would simply be ignored there.

Two public names in this tenant slice, one Deployment, one database, one Cloudflare R2
bucket.

| Name | Serves | Auth |
|---|---|---|
| `logs.timestone.cloud.2143.me` | `POST /v1/upload` (the game client), `GET /healthz`, `GET /readyz` | HMAC signature |
| `logreview.timestone.cloud.2143.me` | the review page, `/file/<id>`, `/auth/*` | Pocket ID login, group `tenant-timestone-admin` |

Both listen on one pod: the uploader is public and deliberately dumb, the review page is
behind OIDC. Each listener rejects a request whose `Host` is not its own (421), so the
upload key never opens the review page and a review session never reaches the uploader.

## What runs

- **`app`** — the HTTP server. Writes an accepted upload to the `spool` PVC
  (`/spool/<yyyy>/<mm>/<dd>/<id>-<name>`) and a `spooled` row to Postgres; every rejected
  upload except a rate-limit 429 becomes a `rejected` row with a `reject_reason`, so a
  flood of bad signatures is visible in the review page instead of only in logs.
- **`ship`** — the same image with `args: ["ship"]`. Polls the app over `127.0.0.1:8081`
  with a bearer token, PUTs each blob to `s3://timestone-logs/logs/...` over the public
  internet,
  `HEAD`s it, then acks. On success the app marks the row `shipped` and deletes the spool
  file; on failure it increments `attempts`, stores `last_error`, and at the twelfth
  attempt marks the row `failed` and keeps the file.
- **`logs-db`** — CloudNativePG, 2 instances, `local-path`, anti-affinity by hostname.
  `logs-db-app` (rendered by the operator) holds the connection string in `fqdn-uri`.
- **native Barman** (`spec.backup.barmanObjectStore` on the `Cluster`, plus `logs-db-daily`) —
  streams WAL and takes a base backup at 04:17 UTC into `s3://timestone-logs/db/`, 14-day
  retention. It is the *in-tree* form deliberately: the Barman Cloud **plugin** cannot work
  here, because it hands the instance manager a unix socket in a shared volume and under
  gVisor that volume is a 9p mount where the socket never appears — the sidecar logs
  `Starting plugin listener` while the manager reports `wal archive plugin is not available`
  forever, and the operator then cycles instance Pods. In-tree barman runs `barman-cloud`
  inside the postgres container, so there is no socket. It is deprecated upstream (removed in
  CloudNativePG 1.32), which is a migration to schedule rather than a detail to forget.

The object store is Cloudflare R2, reached over the public internet, so this workload needs
no tunnel and no `egress.extra` exception in `cloud-argo/tenants/timestone.yaml`: the tenant
baseline already permits outbound 443. Endpoint, bucket and credentials come from the
`cf_endpoint`, `bucket_name`, `cf_access_key` and `cf_secret_key` keys of `kv/timestone-logs`;
`S3_REGION` is the literal `auto`, which is what R2 signs with. The endpoint is stored with a
trailing slash, and the client trims it — path-style addressing would otherwise sign
`//bucket/key`.

## One operational hazard: a sync that changes nothing

Twice during the first deploy the Application reported `Synced` at the right revision while the
live objects still had the previous spec: the Deployment kept the old `S3_*` env, and the
ObjectStore kept the old endpoint. A hard refresh did not change the verdict; deleting the
object made Argo recreate it from git with the correct spec, so its desired state was right and
the *apply* was the no-op. The controller's log shows `serverSideApply:false` and only an entry
for objects it actually sent.

If a change lands in git and the cluster does not move, compare before trusting the badge:

```sh
git -C tenant-timestone pull
kubectl -n t-timestone-web diff -f deploy/logs/app.yaml
```

A non-empty diff on a `Synced` Application is this bug. Deleting the affected object forces the
recreate and is safe for everything here except the `Cluster` (which rolls instances, so prefer
patching that one).

## The upload contract

Headers, all required:

```
X-Timestone-Key:        2026-12                 key id, must be in the ring
X-Timestone-Time:       1700000000              unix seconds, ±900 tolerated
X-Timestone-Nonce:      00112233445566778899aabbccddeeff   32 hex, single use for 15 min
X-Timestone-Sha256:     <64 lowercase hex>      SHA-256 of the file bytes
X-Timestone-Size:       <bytes>
X-Timestone-Name:       crash.log               percent-encoded; .log/.txt/.zip only
X-Timestone-Signature:  <base64>                HMAC-SHA256 over the canonical string
```

Canonical string, newline-separated, no trailing newline:

```
v1
<key id>
<time>
<nonce>
<sha256 hex>
<size>
<name>
```

Body is either `multipart/form-data` with a `file` part (and an optional `meta` JSON part)
or the raw file bytes. The signature always covers the `file` part only — never the
multipart envelope. `201` returns `{"id","sha256","size"}`.

Rejections: `401` unknown key or bad signature, `400` digest/size mismatch or clock skew,
`429` replayed nonce, `413` over 32 MiB, `415` extension, `507` spool over 1 GiB, `503` DB.

A worked example that signs and posts a file:

```sh
printf 'line one\nline two\n' > /tmp/x.log
python3 - <<'PY'
import base64, hashlib, hmac, json, secrets, time, urllib.request
key = json.load(open("/tmp/timestone-hmac-keys.json"))[0]   # not in this repo
kid, secret = key["id"], base64.b64decode(key["secret"])
data = open("/tmp/x.log", "rb").read(); name = "x.log"
sha, ts, nonce = hashlib.sha256(data).hexdigest(), int(time.time()), secrets.token_hex(16)
canon = f"v1\n{kid}\n{ts}\n{nonce}\n{sha}\n{len(data)}\n{name}"
sig = base64.b64encode(hmac.new(secret, canon.encode(), hashlib.sha256).digest()).decode()
b = "----t" + secrets.token_hex(8)
body = (f'--{b}\r\nContent-Disposition: form-data; name="file"; filename="{name}"\r\n'
        "Content-Type: application/octet-stream\r\n\r\n").encode() + data + f"\r\n--{b}--\r\n".encode()
req = urllib.request.Request("https://logs.timestone.cloud.2143.me/v1/upload", data=body,
    method="POST", headers={"Content-Type": f"multipart/form-data; boundary={b}",
    "X-Timestone-Key": kid, "X-Timestone-Time": str(ts), "X-Timestone-Nonce": nonce,
    "X-Timestone-Sha256": sha, "X-Timestone-Size": str(len(data)),
    "X-Timestone-Name": name, "X-Timestone-Signature": sig})
print(urllib.request.urlopen(req, timeout=30).read().decode())
PY
```

## Rotating the upload key

The key is embedded in the game client, so rotation is a ring, never a cutover:

1. Add an entry to `hmac_keys` in OpenBao `kv/timestone-logs` (a JSON array of
   `{"id","secret"}` with `secret` base64, 32 bytes), keeping the old one.
2. Ship a client build that uses the new id. The server loads the ring from `KEYS_FILE` at
   startup, so after changing `hmac_keys` restart the Deployment
   (`kubectl -n t-timestone-web rollout restart deploy/logs` — needs the optional kubectl
   access in this repo's README; otherwise touch any value in `deploy/logs/app.yaml` and let
   Argo roll it). The old key keeps working throughout, which is the point of the ring.
3. After a release or two, drop the old entry. Rows keep their `key_id`, so history stays
   attributable after the key is gone.

The key is a spam gate, not a secret: anyone can extract it from the exe. It stops
drive-by posting, and the ring lets a leaked id be dropped without losing data.

## Operating it

| Symptom | Look at | Do |
|---|---|---|
| Uploads 507 | `/readyz` (`pending`), `kubectl -n t-timestone-web exec deploy/logs -c app -- df -h /spool` | R2 is unreachable; nothing to do but wait — the spool drains when shipping resumes |
| `pending` climbing | `ship` container logs | `401` means the internal token drifted between containers; a permanent S3 error marks rows `failed` at attempt 12 |
| Rows stuck `failed` | review page, `last_error` | fix the cause, then `PUT` the blob by hand or re-upload; the file is still on the spool |
| Review page 403 after login ("you are not in tenant-timestone-admin") | the app log line `not in the allowed group`, which prints the claims received | read it before believing the message: if `groups` is empty the cause is the *scope*, not the membership. The app must request `groups` at the identity provider (`loginScope` in `oidc.go`, fixed in `09ebe6d`) — Pocket ID only sends the claim when it is asked for. If the claim carries a display name ("Cloud Timestone") rather than the slug, change `OIDC_ALLOWED_GROUP` instead |
| Review page 500 | app logs, `DATABASE_URL` | `logs-db` not Ready: `kubectl -n t-timestone-web get cluster logs-db` |

Logs are evidence: the bucket has no lifecycle rule and nothing here deletes an object.
Deleting a blob is a manual decision.
