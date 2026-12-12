# logs — upload, shipping and review

> Kept at the repository root on purpose: the tenant's Argo CD Application loads every file
> under `deploy/` (`directory.recurse: true`, no `exclude`), and a Markdown file there fails to
> decode as a manifest and blocks the whole sync. Only YAML belongs under `deploy/`.

Two public names in this tenant slice, one Deployment, one database, one bucket in
the home SeaweedFS.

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
  with a bearer token, PUTs each blob to `s3://timestone-logs/logs/...` over `wg-home`,
  `HEAD`s it, then acks. On success the app marks the row `shipped` and deletes the spool
  file; on failure it increments `attempts`, stores `last_error`, and at the twelfth
  attempt marks the row `failed` and keeps the file.
- **`logs-db`** — CloudNativePG, 2 instances, `local-path`, anti-affinity by hostname.
  `logs-db-app` (rendered by the operator) holds the connection string in `fqdn-uri`.
- **`logs-db-backup` / `logs-db-daily`** — Barman streams WAL and takes a base backup at
  04:17 UTC into `s3://timestone-logs/db/`, 14-day retention.

The S3 path exists because the tenant's NetworkPolicy excludes `192.168.0.0/16`; the
`egress.extra` entry in `cloud-argo/tenants/timestone.yaml` is the reviewed exception, and
the router's `wg: platform -> seaweed s3` rule plus the tunnel peer in
`dotfiles/nixos/platform/wg-home-peers.nix` are its other half. Pod traffic is masqueraded
to the node's `wg-home` address, so nothing routes the cluster's pod CIDR into the home LAN.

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
| Uploads 507 | `/readyz` (`pending`), `kubectl -n t-timestone-web exec deploy/logs -c app -- df -h /spool` | the tunnel or SeaweedFS is down; nothing to do but wait — the spool drains when shipping resumes |
| `pending` climbing | `ship` container logs | `401` means the internal token drifted between containers; a permanent S3 error marks rows `failed` at attempt 12 |
| Rows stuck `failed` | review page, `last_error` | fix the cause, then `PUT` the blob by hand or re-upload; the file is still on the spool |
| Review page 403 after login | `/readyz`, the `groups` claim | the Pocket ID user is not in `tenant-timestone-admin` |
| Review page 500 | app logs, `DATABASE_URL` | `logs-db` not Ready: `kubectl -n t-timestone-web get cluster logs-db` |

Logs are evidence: the bucket has no lifecycle rule and nothing here deletes an object.
Deleting a blob is a manual decision.
