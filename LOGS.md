# logs — ingest from R2, review in the browser

> Kept at the repository root because Argo CD loads only manifests under `deploy/`; this file
> would simply be ignored there.

The mod uploads to upstream's Cloudflare Worker at `logs.hero.rehab`, which writes each body to
the R2 bucket `timestone-logs`. Nothing here receives an upload any more: this tenant reads the
bucket, parses what it finds, and serves it to a signed-in admin.

```
umvc3.exe (+ Timestone.asi)
  │  POST https://logs.hero.rehab/upload/{crash,log,desync,crashreplay}
  │  x-timestone-version, x-timestone-install, x-timestone-sent; a desync also -match and -game
  ▼
Cloudflare Worker (tilderain/Timestone, tools/log_worker/worker.js)
  │  caps 1 000 000 B crash / 2 000 000 B log / 300 000 B replay (compressed), 4 uploads/min per IP,
  │  one Discord line per upload, body must look like a crash, a session log or a replay
  ▼
R2 bucket timestone-logs:  crash|log/<version>/<YYYY-MM-DD>/<install>-<uuid>[-manual|-auto].log[.gz]
                           crash|desync/<version>/<YYYY-MM-DD>/<install>-<uuid>[-manual|-auto].tsr[.gz]
                           (a desync name may start with <match>-g<game>-)
  ▼  logloader, one pass every 5 minutes
Postgres (CNPG logs-db): objects, crash_facts, session_facts, replay_facts, analyses
  ▼
logreview.timestone.cloud.2143.me — Pocket ID login, group tenant-timestone-admin
```

## What runs

- **`logreview`** — the review Deployment, one replica. The image's entrypoint (`/logs serve`)
  answers only on `logreview.timestone.cloud.2143.me`; any other `Host` gets `421`. The list is
  `/`, an object's facts are `/object/<id>`, and `/object/<id>/raw` streams the stored body
  (gzip bytes exactly as the Worker wrote them). `/healthz` and `/readyz` answer on any Host.
- **`logloader`** — the same image, `command: ["/logloader", "load", "--every=5m"]`. Each pass
  lists `crash/`, `log/` and `desync/`, upserts what is new, then parses whatever is due and
  records one `rules` analysis per crash or log. A replay gets its `replay_facts` and no analysis.
  A model analyzer runs only if `LOGLOADER_MODEL_URL` is set.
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

Why a Deployment for the loader rather than a CronJob: a pod created seconds ago cannot reach
the database. The node programs this namespace's network-policy chains asynchronously, so the
first connection is refused (reproducible: refused at t=0, reachable at t=10 s). A 5-minute
CronJob therefore died at startup every time; a long-lived process pays that once, and
`--every` retries the startup connect until the database answers. `logreview` retries its own
startup connect the same way, every 2 s.

The bucket is Cloudflare R2, reached over the public internet, so this workload needs no tunnel
and no `egress.extra` exception in `cloud-argo/tenants/timestone.yaml`: the tenant baseline
already permits outbound 443. Endpoint, bucket and credentials come from the `cf_endpoint`,
`bucket_name`, `cf_access_key` and `cf_secret_key` keys of `kv/timestone-logs`; `S3_REGION` is
the literal `auto`, which is what R2 signs with. The endpoint is stored with a trailing slash
and the client trims it — path-style addressing would otherwise sign `//bucket/key`.

## The key layout

```
crash/0.6.100/2026-12-13/7148ca4a7148ca4a7148ca4a7148ca4a-6f1c2d3e-0000-4000-8000-000000000001.log.gz
└─┬──┘ └──┬──┘ └───┬────┘ └─────────────┬──────────────┘ └──────────────┬───────────────┘ └─┬─┘
 kind    version    day                 install id                       uuid                gzip
```

- **kind** — the first segment, plus the extension: `crash`, `log`, `desync`, or `crashreplay` for a
  `.tsr` under `crash/` (the replay of the netplay game that crashed). It tells the loader which
  parser and facts table to use. A `.tsr` body is a binary TSRP replay, not text, so the review page
  offers only its facts and the raw download.
- **version** — the `x-timestone-version` header with everything but digits and dots stripped,
  cut to 16 characters, or `unknown`. The body's own `TIMESTONE_VERSION=` line is stored
  separately as `version_body`; the UI shows that and falls back to this.
- **day** — the *upload* day in UTC (`new Date().toISOString().slice(0,10)`), not the day the
  crash happened.
- **install id** — the `x-timestone-install` header when it is 32 hex characters, else
  `anonymous`. It groups a machine's uploads without naming it.
- **match and game** — a `desync/` name may start with `<match>-g<game>-` (16 hex characters and the
  game's number, from `x-timestone-match` and `x-timestone-game`), so both players' replays of one
  game list side by side. The loader accepts the prefix and does not store it; `replay_facts` has
  the match and game from the replay itself.
- **`-manual` / `-auto`** — after the uuid, from the `x-timestone-sent` header: the player sent the
  file by hand, or the mod did. Older versions send no header and their names have no ending. The
  loader accepts it and does not store it.
- **gzip** — the Worker gzips nothing itself; the mod sends a gzip body and the Worker adds `.gz` to
  the name. The loader sniffs `1f 8b`, so a mislabelled body still decompresses.

The legacy `logs/<yyyy>/<mm>/<dd>/<file>` prefix (7 objects from the retired HMAC upload path)
does not match this layout and is deliberately not indexed by the loader's `--prefixes`.

## The tables

| Table | One row per | Filled from |
|---|---|---|
| `objects` | R2 object | the listing and the key: `bucket,key` unique, `etag`, `kind` (`crash`/`log`/`desync`/`crashreplay`), `version_key`, `install_id`, `day`, `size_bytes`, `last_modified`, `gzip`, `status` (`new`/`parsed`/`failed`), `attempts`, `last_error` |
| `crash_facts` | crash body | `version_body`, `commit`, `reason`, `code`, `module`, `module_offset`, `backtrace` (jsonb), `registers` (jsonb), `loaded_characters` |
| `session_facts` | session log | `version_body`, `windows_build`, `cpu`, `logical_cores`, `memory_mb`, `power_source`, `started_at`, `line_count`, `error_lines` (jsonb) |
| `replay_facts` | replay (`desync`, `crashreplay`) | the 384-byte TSRP header: `build`, `commit`, `started_at`, `frames`, `desync_frame`, `crash_frame`, `end_reason`, `winner` (255 = none), `local_side`, `game_id`, `match_id` (empty in older files), `chars` (jsonb, character ids by team) |
| `analyses` | (object, analyzer, version) | `output` (jsonb), `score` |

A changed `etag` means the object was rewritten, so it goes back to `new` with a fresh attempt
budget. An object is due while `status <> 'parsed'` and `attempts < 5`; a pass drains the queue,
so one run catches up after an outage.

## Running a pass on demand

```sh
kubectl -n t-timestone-web rollout restart deploy/logloader
kubectl -n t-timestone-web logs deploy/logloader -f
```

The restarted process runs one pass immediately (after the startup connect succeeds) and then
every 5 minutes. A pass logs one line:

```json
{"msg":"pass","scanned":8830,"inserted":5,"updated":0,"processed":5,"failed":0,"took":"10.871s"}
```

`updated` counts objects whose etag changed, so it is normally 0. `took` is how long the pass ran.

## When an object fails

`objects.last_error` says why, and the review page shows it next to the row's status.

| `last_error` | meaning | action |
|---|---|---|
| `too-large` | bigger than `--max-object-bytes` (4 MiB) | raise the flag on the Deployment |
| `bad-gzip: …` | the body claims gzip and is not | none: the bytes are evidence, leave them |
| `no crash header` | a `crash/` body with no `=== UMVC3Hook crash` block | read the raw body |
| `no replay header` | a `.tsr` body shorter than 384 bytes or not starting with `TSRP` | read the raw body |
| anything else | usually a store or network error | read it, fix the cause, then requeue |

After 5 attempts the object stops being due. To try it again once the cause is fixed:

```sql
UPDATE objects SET status='new', attempts=0, last_error=NULL WHERE status='failed';
```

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

## Operating it

| Symptom | Look at | Do |
|---|---|---|
| No new rows for more than 10 minutes | `kubectl -n t-timestone-web logs deploy/logloader` | the pass line says whether listing (`scanned`) or the database failed; a `startup: not reachable yet` line means the database was restarted under it — it retries |
| `/readyz` shows `failed` climbing | `objects.last_error` | see the failure table above |
| Review page 403 after login ("you are not in tenant-timestone-admin") | the app log line `not in the allowed group`, which prints the claims received | read it before believing the message: if `groups` is empty the cause is the *scope*, not the account. The app must request `groups` at the identity provider (`loginScope` in `oidc.go`) — Pocket ID only sends the claim when it is asked for. If the claim carries a display name ("Cloud Timestone") rather than the slug, change `OIDC_ALLOWED_GROUP` instead |
| Review page 503 | app logs, `DATABASE_URL` | `logs-db` not Ready: `kubectl -n t-timestone-web get cluster logs-db` |
| `/object/<id>/raw` answers 502 | app log `raw: s3 get failed` | R2 is unreachable or the object was deleted by hand; the parsed facts are still readable |

Logs are evidence: the bucket has no lifecycle rule and nothing here deletes an object. Deleting
a blob is a manual decision — and because the loader only re-lists, a deleted blob leaves its
row behind as `parsed` with the raw link broken.
