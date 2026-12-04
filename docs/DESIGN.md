# forge-perf design

Line references point at these commits: fil-forge/smelt `878700b`, piri `448f702`, ingot `c08e0f1`, infra-nodes `82c23b2` and infra-central `05073ee` (each `main` on 2026-09-25); fil-one/storage-qualification `5cfeaf3`; and minio-go `v7.3.0`. storage-qualification is private; its references serve readers with access. **[unverified]** marks behavior not yet confirmed; **[est]** marks an estimate.

## 1. What forge-perf measures

forge-perf tracks one number: the sustained ingest rate of the Forge storage stack under the storage-qualification drill's import profile (~128 MiB objects). The number is p5 of 30-second windows, the highest rate at least 95% of the windows held (`storage-qualification/internal/evidence/sustained.go:69-83`). The page shows the median beside it. Each run's record also carries the same two figures for the drill's read streams: read-back, one GET of each whole blob 30 to 60 seconds after it was written, and restore, workers reading older blobs in block-sized ranges. Both read from ingot's local spool on the box's NVMe, which keeps every blob it accepted until spool eviction exists, so their rates measure ingot's read path from the spool.

A dedicated EC2 box runs every Forge service from the published `ghcr.io/fil-forge/<svc>:main` images. A run starts whenever one of those images changes on main, or smelt does, or the harness (fil-one/storage-qualification, which builds the drill). The box pins every image by digest for the run, wipes everything afterwards, and publishes the result with the full commit and digest of every component.

The page shows the number as a thermometer. The mercury is the latest valid p5, and three gates mark the measured ceilings of three instance types: for each, the lower of its sustained S3 PUT throughput and its NVMe sequential write throughput. A gate lights when a valid run's p5 reaches it. Each ceiling measures one limit in isolation, so the stack's reachable rate sits below it. The top gate's instance has a raw NIC figure of 4.25 GB/s, above the drill's 3 GB/s target.

## 2. The topology modeled

The box models a production appliance at a storage provider's site about 25 ms round trip from AWS us-east-2 (Ohio), where the central services run. The appliance's blob storage is the provider's HDD-backed S3 service at the same site.

| Production | On the box |
|---|---|
| Appliance NVMe: OS, Postgres, ingot spool, Docker | Instance-store NVMe holds every Docker volume |
| Provider S3 behind piri, same site | AWS S3 in us-east-2 through a gateway endpoint, no added delay |
| Central services in Ohio | Same host, 25 ms round trip added between node and central containers |
| S3 clients at the appliance's site | Drill on the same host, Docker bridge to ingot, no added delay |
| No indexer or IPNI on dev and staging | piri's indexer and IPNI announce settings removed; sprue's indexer cleared |

Dev piri omits both indexer settings, which make `blob/accept` fail when no indexer answers (`infra-nodes/nodes/dev/apps/config/piri/piri-base-config.toml.tpl:33-36`). smelt's indexer, IPNI and redis containers stay up, idle, since ingot and piri depend on them (`smelt/systems/ingot/compose.yml:58`).

The page states these gaps beside the number:

- smelt's services talk plain HTTP/1.1, where production uses TLS and HTTP/2. The box therefore opens more TCP connections than production does, and it skips TLS and the proxy hop.
- Central services and the drill client share the host's CPU, and the client hashes every body with SHA-256.
- The added delay has no jitter or loss.
- AWS S3 is probably faster than the provider's HDD-backed S3.

smelt's ingot also follows swarf's revocation firehose and reaches OpenBao over TCP (`smelt/systems/ingot/config/config.yaml:45-46, 59`), which dev's ingot does not (`infra-nodes/nodes/dev/apps/config/ingot/config.yaml.tpl:72`).

## 3. The box and its tiers

One persistent box runs in the dev account (654654381893, us-east-2): tier 3, because tier 2's 17 Gbps network bounded the number (a tier 2 nightly sent 2.13 GB/s out while it ingested 1.77 GB/s). Campaigns run short-lived boxes beside it: a campaign box runs one committed set several times, publishes and is destroyed. All three are Graviton5 m9gd instances on one pinned arm64 Ubuntu 24.04 AMI; type and architecture are OpenTofu variables.

| Tier | Type | Cores | Memory | Instance store (4 KiB read/write IOPS) | Network | On-demand |
|---|---|---|---|---|---|---|
| 1 | m9gd.2xlarge | 8 | 32 GiB | 474 GB (174k / 87k) | 4.25 Gbps baseline, 17 burst | ~$367/month |
| 2 | m9gd.8xlarge | 32 | 128 GiB | 1,900 GB (698k / 349k) | 17 Gbps | ~$1,468/month |
| 3 | m9gd.16xlarge | 64 | 256 GiB | 3,800 GB (1.40M / 698k) | 34 Gbps | $4.02/hour while it runs |

Two AWS budgets on the `Project` tag alert by email: `forge-perf-monthly` when actual or forecast monthly spend passes `budget_monthly_usd` in `terraform/envs/bootstrap/account/terraform.tfvars`, and `forge-perf-internet-egress` when internet egress passes $25 in a month.

The persistent box sleeps between runs. With `SLEEP_WHEN_IDLE=1` in `config/launch.conf` it powers itself off when a poll finds nothing to do, and a Lambda outside the box starts it for the nightly run, a `/forge-perf` request or a new image set (docs/runner.md, "Sleeping"). The box then bills for compute only while it runs, and asleep costs only its root volume, which is what makes tier 3 affordable as the persistent box. Each start can land on a different host, so the per-trigger noise band is measured across restarts: the three runs behind `calibration/noise/main-per-trigger.json` each started from a fresh boot after the box slept (forge-perf commit 740e5d6).

The instrument is everything that measures the Forge images: box type, AMI, kernel, Docker, smelt, the harness, the third-party images and forge-perf itself. Each change to it is a reviewed PR and a marker on the page.

### OpenTofu

The layout follows infra-nodes and infra-central (`versions.tofu`, a `versions.tf` refusing Terraform, provider `~> 6.0`, `allowed_account_ids`, `default_tags` with `Project = forge-perf`, committed tfvars, `shared/constants`), on OpenTofu 1.12.5.

| Root | Applied by | Holds |
|---|---|---|
| `envs/bootstrap/account` | operator | state bucket `forge-perf-tfstate-654654381893`, CI roles, results bucket, requests bucket, piri IAM user, budgets |
| `envs/network` | `deploy.yml` on main | `172.31.200.0/24` in the default VPC, its route table and S3 gateway endpoint |
| `envs/box/main` | `deploy.yml` on main, after approval | the persistent box and its piri buckets |
| `envs/box/campaign` | `campaign.yml` | a campaign or calibration box, destroyed after use |

Each box root pre-creates piri's six buckets (`forge-perf-piri-<box>-654654381893-piri-0-<store>`, stores from `piri/pkg/fx/store/s3/provider.go:48-96`) with a one-day expiry. The security group has no ingress; Session Manager is the only way in. `ami_id` is pinned in the constants module, where infra-nodes looks its AMI up at create time (`infra-nodes/terraform/modules/node/main.tf:18-36`), because a new kernel is an instrument change. A resize or replacement mid-run would lose the run, so `apply-box-main` waits for a reviewer's approval, given once the box is held idle (§10).

The instance role reads `/forge-perf/*` parameters, writes its own prefixes of the results bucket without read or delete, and empties its own piri buckets. The persistent box's role also takes `/forge-perf` requests from `requests/` in the requests bucket and answers in `status/`; a fourth OIDC role, `forge-perf-ci-request`, trusted from the main ref of ingot, piri, sprue and hilt only, may add a request and read an answer and nothing else. The OIDC roles follow `infra-central/terraform/modules/github-actions-iam/main.tf:23-48`: `forge-perf-ci-plan` for pull requests, `forge-perf-ci-apply` and `forge-perf-ci-results` for main. The account also holds dev, so the apply role cannot stop, modify, delete or retag an EC2 resource lacking `Project = forge-perf`. main carries infra-nodes' ruleset, since any merge to forge-perf, smelt or storage-qualification main, a new tracked `:main` image, or a `/forge-perf` request's `pr-*` image built from a branch of a tracked service repository runs code on the box as root. Write access to a tracked service repository is therefore access to the box. A `/forge-perf` request needs a comment from a member of that repository (§4).

### Host

`provision.sh` is idempotent and pins the tools in `host/versions.env`: Docker CE and Compose from Docker's apt repository, held; Go 1.27 with `GOTOOLCHAIN=local`; ucantool v0.1.0 at infra-nodes' checksum, so smelt's `init.sh` never installs `@latest` (`smelt/scripts/init.sh:40-53`); AWS CLI v2. fio, jq, zstd, git, curl and the other Ubuntu archive tools are installed unpinned, and `scripts/host/box-facts.sh` reports the version of each. infra-nodes uses Ubuntu's `docker.io` (`infra-nodes/terraform/modules/node/files/bootstrap.sh.tftpl:29-40`), but `noble-updates` keeps only the newest build, and Docker's repository lets a replaced box install the same one. `provision.sh` also purges unattended-upgrades, holds kernel packages and snaps, loads `sch_netem`, `sch_prio` and `cls_u32`, and moves Docker's address pools to `10.213.0.0/16`, clear of the VPC. A run records the box facts (instance type, AMI, kernel, Docker, CPU and NVMe model) and refuses to start with an unsynchronized clock or on a CPU without `sha2`, since SHA-256 would fall back to software.

| Unit | What it does |
|---|---|
| `forge-perf-nvme.service` | formats the instance store before `docker.service` (§6) |
| `forge-perf-recover.service` | closes out a run a reboot interrupted |
| `forge-perf-poll.timer`, `forge-perf-nightly.timer` | call `poll.sh` every 5 minutes and at 03:00 UTC |
| `forge-perf-run.service` | `run.sh`; `Type=oneshot`, `TimeoutStartSec=6h`, `TimeoutStopSec=45min`, `KillMode=mixed`, `ExecStopPost=wipe.sh --if-dirty`, no `Restart=`, as infra-nodes' reconcile unit |
| `forge-perf-campaign.service` | campaign boxes only: one set, N times, each through `forge-perf-run.service` |
| `forge-perf-final-flush.service` | campaign boxes only: at shutdown, after the run and campaign units stop and before the network goes, uploads what the outbox holds |
| `forge-perf-experiment.service` | one experiment's pair, each run through `forge-perf-run.service`; started by `poll.sh`, never enabled |

The units use `Wants=` and `After=docker.service`, since `Requires=` would stop them with Docker. Between runs `poll.sh` calls `update.sh`, modeled on infra-nodes' reconcile (`infra-nodes/scripts/host/reconcile.sh:16-29`, `infra-nodes/scripts/host/lib.sh:145-184`): re-exec from a copy, reset to `origin/main`, sync units, rerun `provision.sh` when `host/` changed, enable the units in `systemd/enabled.<mode>`. Campaign boxes never update.

## 4. A run from trigger to published result

Every five minutes a poll resolves a set: the smelt SHA, the harness SHA and the digest of every image under test. A run starts when the set differs from the last one started; the newest set wins, and at most one run is pending. A nightly run starts at 03:00 UTC regardless. There is no webhook, self-hosted runner or inbound port.

| Input | Resolved by | Triggers |
|---|---|---|
| `ghcr.io/fil-forge/{ingot,piri,sprue,hilt,swarf,delegator,piri-signing-service,did-method-plc,indexing-service}:main`, `guppy:main-dev` | anonymous GHCR manifest `HEAD` | yes |
| smelt main, storage-qualification main | `git ls-remote`; mirrors also fetch `refs/pull/*/head`, so a SHA outlives its branch | yes |
| postgres, openbao, dynamodb-local, redis, smtp4dev, storetheindex, filecoin-localdev, minio, netshoot, otelcol-contrib (trace collector) | digests in `config/images.lock` | no; a bump is an instrument change |
| forge-perf | `update.sh` between runs | no |

Runs follow storage-qualification main, which accepts the `--stop-ingest-at` flag smelt's wrapper requires (`smelt/scripts/perf-drill.sh:241-252`). Setting `SQ_PIN` in `config/harness.conf` holds the harness at one commit instead, and harness main then does not trigger runs.

**Experiments.** A developer comments `/forge-perf` on a pull request in a tracked service repository. That repository's workflow builds the pull request's head as `ghcr.io/fil-forge/<service>:pr-<n>-<sha7>` and, through the OIDC role `forge-perf-ci-request`, writes a request object to the private bucket `forge-perf-requests-654654381893`. Each poll lists the requests oldest first, refuses one that breaks a rule, and queues the rest. Between live runs it starts the oldest as `forge-perf-experiment.service`: the current main set (A), then the same set with that one image's digest replaced (B), as A B or A B B A, back to back at the per-trigger size. The pair runs atomically, so no live run or update starts inside it; live per-trigger and nightly runs always go first, none starts between 02:30 and 03:30 UTC, and at most four start per UTC day. The runs publish as series `experiment`, which never moves the thermometer, lights a gate or posts to Slack. The box writes the request's status beside it, and the workflow reports the medians and p5 of both sets and their difference against the noise band on the pull request (docs/runner.md, "Experiments").

`/var/lib/forge-perf/state/` holds `pending.json`, `current.json` (with the run's phase), `last-started.json`, and a `hold` file that survives reboots. A set that ended `failed`, or `no_data` for a Forge-side reason, waits for the nightly. A set stopped by an infrastructure failure (image pull, SSM, S3, mirror fetch) is retried up to three times, 15 minutes apart. Each poll writes `published/<box>/heartbeat.json` and retries the outbox, a directory on root that holds uploads until S3 accepts them.

### Steps of one run

| Step | What happens | On failure |
|---|---|---|
| Before preflight | a settings file for the instance type, with `WORKERS` set; otherwise the run stops before it starts, with no record | none |
| Preflight | no containers, volumes or `forge-network`; empty piri buckets; synchronized clock; clean checkout; secrets from SSM to tmpfs | `no_data` |
| Checkout | smelt and the harness from the mirrors at the set's SHAs; build the drill | `no_data` |
| Images | set each image variable in `config/images.tracked` to `<repo>@sha256:<digest>`; pull what is missing; `docker compose config --images` lists only pinned digests | `no_data` |
| Boot, setup | `docker network create --subnet 172.30.0.0/24 forge-network`; `make up` with the rendered manifest, piri's S3 key and indexing off; `INGOT_URL=http://<ingot bridge IP> perf-drill.sh setup` | `no_data` |
| Latency | apply and verify netem (§5) | `invalid` |
| Drill | drop the page cache, snapshot NIC counters, `perf-drill.sh run` under `timeout --signal=INT --kill-after=5m` of `DURATION` + 30 min; watch free NVMe space | classified (§7) |
| Catalog | `ingot catalog usage` in the ingot container, once ingot has shipped the drill's last catalog segments; ingot keeps its default retention, and the walk of each bucket's live catalog reads the segments it retired from Forge with the drill's key | none. Without a settled report the record's `catalog` is null; without the walk with the key, it carries the walk of ingot's disk, whose `missing_blocks` marks `live_bytes` a lower bound |
| Post-check | latency, restarts, addresses, image IDs | `invalid` |
| Record, upload, wipe | build and check the record; upload raw, then record; wipe (§6) | minimal `no_data` record |

Each step runs under `timeout`; an overrun is reason `step_timeout`. `INGOT_URL` points the drill at ingot's bridge address (`smelt/scripts/s3-key.sh:67-68, 136`), bypassing Docker's userspace proxy.

### Drill settings

Values live in `config/settings/<instance type>.env`, so a resize without a settings file for the new type stops runs. A campaign's `--drill` can replace the restore and read-back settings for a diagnostic run, which is then series `calibration` (docs/runner.md, "Campaigns"). Every flag is passed and recorded:

```
bin/drill --provider <run dir>/drill --profile import --stop-ingest-at 100GB \
  --ramp 10s --window 30s --verify-lag-min 30s --verify-lag-max 60s \
  --workers <frozen> --duration 1h --rate-target 6GB --accounts 64 \
  --restore-scale 0.25 --enforce-floor=false --progress 30s --keep-objects
```

- `--stop-ingest-at` is 100GB per trigger and 350GB nightly on tier 1; tier 1's nightly moves to 500GB once ingot's spool frees space (§10). Tier 2 takes 500GB per trigger and 1200GB nightly; at 64 workers a trigger run scored 14 to 15 windows in the sweep, and a nightly scores about 40. `--duration` is 1h per trigger and 4h nightly, enough for 100 GB above 0.028 GB/s and 350 GB above 0.024 GB/s, and on tier 2 for 500 GB above 0.14 GB/s and 1,200 GB above 0.083 GB/s. At 0.1 to 0.5 GB/s a tier 1 trigger run takes 10 to 30 minutes **[est]**.
- `--ramp 10s`: with fixed workers the ramp only delays measurement while its bytes count toward the cap (`storage-qualification/internal/drill/drill.go:604-627`).
- `--rate-target 6GB` is above every tier's ceiling. The drill paces restores from the same rate (`storage-qualification/internal/drill/drill.go:178-179`), so one value keeps the workload equal across tiers.
- `--accounts 64 --restore-scale 0.25` are the import profile's own values (`storage-qualification/internal/drill/profile.go:126`). `--keep-objects` skips the drill's sweep; the wipe deletes everything.

## 5. Latency simulation

A fixed 25 ms round trip, with no jitter and no bandwidth cap, separates the node group from the central group. netem, the Linux kernel's delay-and-loss queueing discipline, runs in each central container's network namespace and delays only packets addressed to node containers. The node containers keep Docker's default `noqueue` interface, so ingot's uploads to piri-0 and piri-0's writes to S3 never wait in a container's qdisc. With a qdisc on the node interfaces, the tier 2 box ingested 1.0 GB/s at 64 workers: TCP retransmitted 3.8% of the nodes' segments while the originals still waited in the queue, and congestion windows averaged 2.4 segments. Removing the qdiscs mid-run, delay included, raised ingest to 1.9 GB/s and cut retransmissions to 0.02%.

| Group (`config/groups.conf`) | Services | Treatment |
|---|---|---|
| node | `ingot`, `ingot-postgres`, `ingot-openbao`, `piri-0`; `piri-postgres` sits only on `piri-storage-net` | filter targets |
| central | `upload`, `postgres`, `hilt`, `hilt-postgres`, `hilt-vault`, `swarf`, `swarf-postgres`, `plc`, `plc-postgres`, `delegator`, `delegator-postgres`, `signing-service`, `dynamodb-local`, `minio` | prio qdisc with netem |
| other | `blockchain`, `email`, `guppy`, `indexer`, `redis`, `ipni`, `piri-minio`, the host, AWS S3 | undelayed |
| one-shot | `ingot-openbao-init`, `piri-postgres-init`, `upload-init`, `hilt-init`, `hilt-vault-init`, `ipni-init`, `delegator-init` | must have exited 0 |

A service in no list stops the run. `netem.sh apply` runs a pinned netshoot sidecar with `NET_ADMIN` in each shaped container, picks the interface holding its forge-network address, and installs:

```sh
tc qdisc add dev "$dev" root handle 1: prio bands 4 priomap 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
tc qdisc add dev "$dev" parent 1:4 handle 40: netem delay 25ms limit 100000
tc filter add dev "$dev" parent 1: protocol ip prio 1 u32 match ip dst <node-ip>/32 flowid 1:4
```

The all-zero priomap keeps unfiltered traffic in band 1. Delaying central egress to node addresses adds one round trip to every exchange across the boundary, handshakes included: a node's request reaches a central service at once and the reply waits, and a central service's call to piri-0 waits on the way out. No heavy traffic crosses a central container's interface: the central MinIO serves only the upload service. Healthchecks and Docker's DNS stay on loopback, undelayed.

`netem.sh verify` runs before and after the drill. Across the boundary, in both directions, the median of 20 pings per pair and the median of 10 TCP connects must fall between 22.5 and 27.5 ms; within a group, and from the host to ingot, the median stays under 1 ms. A container that is gone or not running fails the check, and its probes are skipped. Afterwards the qdiscs must be present, and addresses, container IDs and restart counts unchanged. A failure makes the run `invalid`, numbers kept. A restarted central container (`restart: unless-stopped`, `smelt/systems/upload/compose.yml:41`) comes back without its qdisc, and any restarted container can return on an address the filters or probes no longer match. Calibration also moves 1 GiB from upload to minio, two central containers whose traffic crosses band 1 undelayed, with and without the qdiscs; the rates must agree within 5%.

## 6. Storage and the wipe

All run data lives on the instance-store NVMe: every Docker named volume, through a bind mount at `/var/lib/docker/volumes`, and the per-run checkouts and run directory under `/mnt/forge-perf/nvme/work`. The gp3 root keeps what a wipe spares: pinned images, Go caches, the forge-perf checkout, git mirrors, the journal and the outbox. The AWS CLI files `s3-key.sh` writes (`smelt/scripts/s3-key.sh:133-134`) go to tmpfs through `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE`.

Binding the whole directory catches every named volume smelt creates, future ones included. Central Postgres sits on the NVMe too, so a slow central fsync cannot read as a slow ingot. `forge-perf-nvme.service` takes the one device whose model is `Amazon EC2 NVMe Instance Storage` (`lsblk -dno PATH,MODEL`) and formats it at every boot as ext4, like the infra-nodes data volume (`infra-nodes/terraform/modules/node/files/bootstrap.sh.tftpl:70`), initializing eagerly so no kernel thread writes across the drive during the next ingest:

```sh
mkfs.ext4 -F -q -m 0 -L forge-perf-nvme -E lazy_itable_init=0,lazy_journal_init=0 "$dev"
```

After a plain reboot with a run in progress, the unit mounts without formatting, and recovery stops the containers Docker restarted, collects their logs and the run directory, then wipes. A stop/start or resize always starts from a blank drive.

The wipe, in order:

1. `make nuke YES=1` in the smelt checkout (`smelt/Makefile:246-257`).
2. Remove every remaining container, every volume by name, and `forge-network`. `docker volume prune` touches only anonymous volumes.
3. Empty the six piri buckets and abort their incomplete multipart uploads.
4. Delete the work tree, check that no volume remains, and `fstrim` the mount.
5. Drop the page cache, remove images outside the pinned set, delete secrets from `/run`.

The wipe never stops Docker, so it can run inside a unit ordered after Docker.

smelt's disk check needs `DISK_FACTOR × STOP_INGEST_AT` free on ingot's `/data` (`smelt/scripts/perf-drill.sh:307-324`). With piri's blobs in S3 only the spool grows, and it keeps every ingested byte until ingot's spool cleanup lands (fil-forge/ingot#48). `DISK_FACTOR=1.25` covers spool, Postgres, catalog and logs **[est]**. On tier 1, 350 GB needs 437.5 GB of the 466 GB **[est]** that ext4 leaves on the 474 GB drive; on tier 2, 1,200 GB needs 1,500 GB of about 1,863 GB **[est]** on the 1,900 GB drive. The first 100 GB run checks the factor against `du` of the volumes, and a run whose free space falls under 2 GB ends `invalid` (`disk_low`).

## 7. Results and the page

Raw run data stays in a private bucket. The public record carries a fixed allowlist: rates, counts, outcome class, settings, measured round trips, box facts, full SHAs and image digests. An Action reads records through an OIDC role, commits them to the `results` branch and deploys GitHub Pages, so the box holds no GitHub write credential and no Slack credential. Each new record dispatches it through EventBridge, whose connection holds the only GitHub token, and a schedule catches anything missed.

```
box ──► s3://forge-perf-results-654654381893/raw/<box>/<run_id>/raw.tar.zst   private
    └─► s3://forge-perf-results-654654381893/published/<box>/<run_id>.json    allowlisted record
publish.yml, dispatched by each new record, every 15 min as a fallback, one at a time, role forge-perf-ci-results
    ├─ validate, commit to branch results as runs/<yyyy>/<mm>/<run_id>.json
    └─ build the site from site/, data/ and the records; deploy Pages
```

The bucket is versioned; `raw/` expires after 180 days, `published/` after 90, and the results role cannot read `raw/`. Raw tarballs go up with `aws s3 cp` and a SHA-256 checksum, records with `aws s3api put-object --content-md5 --if-none-match '*'`, so no record is overwritten. A zero exit, or a 412 on a record, clears its outbox entry.

`piri init` prints its config, S3 secret included, on every fresh volume (`piri/cmd/cli/setup/register.go:1086-1105`, `smelt/systems/piri/entrypoint.sh:98-110`). `run.sh` strips those lines before tarring, leaves out the drill's `provider/.env`, and refuses to upload while any piri or harness credential, or the drill's secret, remains in the tree.

### The record

Run IDs are `<box>-<yyyymmdd>t<hhmmss>z` (`main-20261001t120312z`), taken from `time.run_started_at`, and double as smelt's `LABEL`. `schema/run-record.v1.json` sets `additionalProperties: false` everywhere and has no free-text field: every string is an enum, SHA, digest, timestamp, duration or patterned version.

| Group | Contents |
|---|---|
| identity, `time` | `run_id`, `series` (`per-trigger`, `nightly`, `campaign`, `calibration`, `experiment`), `pairing_id`, for an experiment's run its request, service, pull request, commit and role (`main` or `branch`), trigger reason, changed components; UTC `run_started_at`, `stack_up_at`, `drill_started_at`, `drill_finished_at`, `run_finished_at` |
| `box`, `outcome` | box facts; class, reasons, flags, drill exit code, the step that stopped the run and failure codes |
| `drill` | every setting; p5, median and per-window ingest rates; window, byte, blob, request and error counts; piri's failed S3 PUTs (`piri/pkg/store/objectstore/minio/minio.go:67`), which separate S3 incidents from Forge errors; read-back and restore p5, median and per-window rates and restore's ranged GETs a second, grouped as `cache_served` and served from ingot's spool |
| `latency`, `network` | measured round trips before and after; changes in the Elastic Network Adapter's allowance-exceeded counters; egress rate |
| `provenance` | forge-perf, smelt and harness SHAs; each image's repository, digest, revision label and role (`under_test` or `instrument`) |
| `instrument`, `trace` | two fingerprints; for a traced run, the sampling ratio, span and trace counts and the trace file's hash, else `null` |

The record builder copies named fields and nothing else, because the drill's report, console output, evidence notes and failure details are free text; it takes `failures[].code`, a closed set, and named numeric facts. The box checks the record against the schema, a denylist pattern and piri's key ID. The Action repeats the checks, using the schema at the record's own forge-perf SHA, and recomputes the fingerprints; `check.yml` runs the denylist over the tree and commit messages.

One fingerprint hashes the box facts and one the rest of the instrument, minus forge-perf paths in `config/not-instrument` such as `site/`. The page marks a run whose fingerprints differ from the previous run in its series and lists what changed.

### Outcome classes

| Class | When | Mercury, gates | Slack |
|---|---|---|---|
| `no_data` | runner error, stack or setup failed, drill exit 2, `wrote_nothing`, no evidence, interrupted, step timeout, infrastructure failure, record build failed | no | yes; infrastructure only on the third in a row |
| `failed` | integrity failures, or a drill failure code no other class lists | no | on integrity |
| `invalid` | latency check failed, container restarted, image changed, harness mismatch, `read_back_incomplete`, `ingest_cutoff_before_measurement`, no steady windows, disk low, modified checkout, dirty start | no | on latency or restart |
| `availability_warning` | only `availability_error`; the import client does not retry, so one 5xx fails a capped run | shown, numbers kept | no |
| `valid` | drill exit 0, every check passed | yes | one message saying the box recovered |

Series `calibration` and `experiment` post nothing, whatever their class, and leave the alert state of the box's live series as it was.

Flags leave the class alone: `few_windows` (under 20 steady windows, where p5 is the slowest window, `smelt/docs/PERF_TESTING.md:215-216`), `cap_not_reached`, `nic_allowance_exceeded`, `offered_rate_near_median`, `superseded`, `raw_missing`, `cpu_capped`, `traced`, `trace_missing`. A reviewed PR to `data/overrides.json` citing an issue can reclassify a run; records are never edited.

`publish.yml` posts to `#filone-alerts` with `SLACK_BOT_TOKEN`, as `infra-nodes/.github/workflows/smoke.yml:205-238` does, once per box and class until that box records `valid` or `availability_warning`. It also alerts once when a condition on the persistent box starts: its heartbeat is 30 minutes old or six polls in a row fail, unless its last heartbeat says it is asleep; one run has held it for 7 hours; its newest run started more than 26 hours ago; it is not back from sleep 20 minutes after it should be; or it has stayed up idle for over 3 hours with sleeping on (docs/publishing.md, "Alerts"). GitHub disables scheduled workflows in a public repository after 60 days without activity, so the page shows when it was last published.

### The page

A static site in `site/`, with Observable Plot and d3 vendored:

1. The thermometer beside the headline numbers in text. The mercury is the latest valid per-trigger or nightly p5 on the persistent box, with its age and a pointer at its median. Gates come from `data/gates.json`; an unmeasured gate is `null` and drawn dashed. Valid per-trigger, nightly and campaign runs light gates; `calibration` and `experiment` runs never do. With no valid per-trigger or nightly run on the persistent box, the headline gives the latest run's class and reason. Under the ingest numbers the headline gives the same run's read-back and restore p5 and median, and restore's ranged GETs per second. Beside the p5 it names the run's mode (item 3).
2. History, one series at a time: p5 line, dashed median, gate lines, markers for instrument and box changes.
3. The runs table, with ingest, read-back and restore rates and each run's mode (restore-heavy or ingest-heavy: how restore and ingest split the box; restore-heavy runs show the lower p5), opening `#run=<run_id>` with every record field, compare links against the previous run, and the harness SHA as plain text. An experiment's run names its pull request, the set it ran and the other runs of its pairing.
4. How it is measured: the method, the workload (the drill's import profile, ~128 MiB objects) and the gaps from §2.

## 8. smelt settings

Runs follow smelt main: `SMELT_REF` in `config/smelt.conf` is empty, and a commit set there pins smelt instead. Each setting forge-perf uses is opt-in in smelt and reproduces the default stack when unset, so forge-perf keeps no compose override file. `step_checkout` in `scripts/host/run.sh` stops a run whose smelt lacks `KEEP_OBJECTS`, `DISK_FACTOR` or `PERF_EXTRA_METADATA` in its `scripts/perf-drill.sh`, or `PIRI_INDEXER` in piri's entrypoint; `step_images` stops one whose compose does not point piri-0 at the box's S3 endpoint and bucket prefix, or still runs `piri-minio`.

| Setting | What it does in smelt | What forge-perf sets |
|---|---|---|
| piri on external S3 (fil-forge/smelt#58) | the manifest's `storage.s3` (`endpoint`, `bucket_prefix`, `insecure`) points a piri node at a store outside the stack, which then runs without `piri-minio`; the credentials come from `SMELT_PIRI_S3_ACCESS_KEY_ID` and `SMELT_PIRI_S3_SECRET_ACCESS_KEY` in the shell, and piri's entrypoint refuses empty ones | `config/smelt-manifest.yml.tmpl` with the regional endpoint and the box's bucket prefix, from `config/piri-s3.env` and `/etc/forge-perf/box.conf`; piri's key from SSM |
| Indexing off (#59) | `PIRI_INDEXER=off` leaves piri's indexer and IPNI announce settings out of its config; `SPRUE_INDEXER_ENDPOINT` and `SPRUE_INDEXER_DID` pass through to sprue, and empty values clear its indexer | `PIRI_INDEXER=off SPRUE_INDEXER_ENDPOINT= SPRUE_INDEXER_DID=` |
| Third-party images (#60) | `POSTGRES_IMAGE`, `OPENBAO_IMAGE`, `REDIS_IMAGE`, `DYNAMODB_LOCAL_IMAGE` and `SMTP4DEV_IMAGE` select those images, as `IPNI_IMAGE`, `BLOCKCHAIN_IMAGE` and `MINIO_IMAGE` already did; each defaults to smelt's own tag | each as `<repo>@<digest>` from `config/images.lock` |
| Run metadata (#61) | `perf-drill.sh` records full SHAs, each container's image digest and revision label, every setting, and `PERF_EXTRA_METADATA`, one JSON object, verbatim as `extra` | `{"forge_perf": {"run_id": …, "series": …}}` |
| Drill flags and disk check (#62) | a recorded variable per drill flag; `DISK_FACTOR` is the free disk the check needs as a multiple of `STOP_INGEST_AT` (1.25 by default with piri's blobs in an external S3, 2.5 otherwise); the host filesystem is checked only under Docker Desktop | the settings file's values (§4), `CONFIG_NOTE=forge-perf/<run_id>`, `DISK_FACTOR=1.25` |
| Tracing (#66) | ingot, sprue and hilt take `OTEL_TRACES_SAMPLER_ARG` and `OTEL_RESOURCE_ATTRIBUTES` from the shell, and each piri node, like those three, sends traces to `OTEL_ENDPOINT` (or `OTEL_EXPORTER_OTLP_ENDPOINT`) when one is set | for a traced run, the ratio, `forge_perf.run_id=<run_id>` and the collector at `http://otel-collector:4318` (`otel-collector` is `forge-perf-otel`'s network alias, §11) |

piri needs no region setting: minio-go v7.3.0 derives us-east-2 from the endpoint `s3.us-east-2.amazonaws.com` (`minio-go/api.go:299-303`).

## 9. Calibration and ceilings

One session measures all three instance types in turn. A tier's ceiling is the lower of two measurements, each scored as p5 of 30-second windows over its sustained segment.

**S3 PUT.** `cmd/s3-ceiling` reproduces piri's call: minio-go at piri's pin (v7.3.0, `piri/go.mod:44`, when the committed ceilings were measured; CI fails if they diverge), TLS to the regional endpoint, piri's static key, `PutObject` of 134,217,728 bytes from a non-seekable body into the box's own `pdp` bucket, 8 workers per core. AWS documents burst bandwidth as lasting typically 5 to 60 minutes. On m9gd.2xlarge the phase therefore runs 75 minutes and scores its last 30, starting once `bw_out_allowance_exceeded` has risen steadily for 5 minutes. The larger types are rated sustained and run 30 minutes.

**NVMe write.** `scripts/host/ceiling-nvme.sh` discards the device and runs `fio --direct=1 --ioengine=io_uring --rw=write --bs=1M --iodepth=32 --numjobs=4 --size=25% --offset_increment=25%` over it. A 100 GB file write on ext4 sets the ceiling instead if it lands more than 10% lower. S3 PUT sets all three gates (`data/gates.json`): on tier 1 the drive wrote 0.59 GB/s, and S3 PUT held 0.52 GB/s, just under the NIC's 0.53 GB/s baseline.

For each type, `campaign.yml` with `mode=calibration` starts a box and `scripts/operator/calibrate-ceilings.sh <type>` measures it over SSM and tears it down. Evidence lands in `calibration/ceilings/<date>/<type>/` and the gates in `data/gates.json`, in one reviewed PR. A session costs under $25 **[est]**.

**Tier calibration** freezes a type's `WORKERS` and measures the noise bands its runs are judged against. `config/launch.conf` sets `SERIES_LIVE=1`, so runs publish in their own series; with 0, `run.sh` publishes every run but an experiment as series `calibration`. Tier 1's calibration is 20 valid runs of one committed set (`calibration/sets/cal-1.json`), with results under `calibration/` (calibration/README.md, "Tier calibration").

1. Workers sweep. Tier 1's: 16, 32 and 64, two 100 GB runs each, in the order 16, 32, 64, 64, 32, 16. The smallest value within 5% of the best mean p5 and median wins; an availability error disqualifies a value. Tier 1's settings file takes the winner, 32. Tier 2's sweep, at 500 GB, levelled off at 256, and its settings file takes 64, a realistic concurrency no higher than the winner; tier 3's settings file takes tier 2's 64.
2. Repeat runs give each series its noise band, the range an unchanged stack falls in (`calibration/noise/main-<series>.json`). Tier 1's per-trigger band came from five runs at 100 GB and its nightly band from three at 350 GB. The nightly band is still tier 1's; tier 3's per-trigger band, from three 2,000 GB runs each started from a fresh boot (§3), replaced tier 1's. The drill draws a new blob-size seed every run, so the band includes that variation. A band passes when its p5 coefficient of variation is at most 10%. `RAMP` stays 10s unless the first steady window is consistently the lowest.
3. Falsification: three runs with ingot capped at one CPU and three with piri-0 capped at one CPU all land below the lowest p5 of tier 1's per-trigger band (`calibration/falsification/2026-09-27.json`, which records that band). The caps run on a held persistent box as `campaign.sh --cap <service>=1.0`, which publishes every run as series `calibration` with the flag `cpu_capped`.

A run has about cap ÷ (rate × 30 s) windows. At 0.53 GB/s, 100 GB gives 6, 350 GB gives 22 and 500 GB gives 31; at 2.1 GB/s, 500 GB gives 7. Any valid run can light a gate, and one under 20 windows carries `few_windows`. Tier 3 runs 2,000 GB per trigger, which gives 22 windows at 3 GB/s.

## 10. Operations

**Access:** `scripts/operator/ssm-session.sh main`, then `scripts/host/status.sh` for the hold, sets, last run and timers. `scripts/operator/hold.sh main on|off` sets the hold once the box is idle, and `box-update.sh main` runs `update.sh` over SSM.

**Resizing the persistent box:** a reviewed PR sets `instance_type` in `terraform/envs/box/main/terraform.tfvars` and adds `config/settings/<type>.env`, since `run.sh` refuses every run on a type without one. Once the box is held and idle, a reviewer approves `apply-box-main`, and `deploy.yml` stops, modifies and starts the same instance, whose instance store comes back blank (docs/operations.md, "The persistent box"). The page marks the first run on the new type. When one committed set runs on both types under one pairing ID (`campaign.sh --set <file> --pairing <id>`), the page also compares the two types' medians at the largest size both ran (docs/publishing.md, "The page"); past values never change. The steps are in docs/operations.md, "Tier 1 to tier 2", including `box-update.sh main` on the held box after the merge and the budget raise.

**A campaign:** commit a set and dispatch `campaign.yml` (`instance_type`, `hours` from 1 to 24, `set`, `runs`, `size`, `workers`, `duration`, `mode`). The box sweeps workers when given a list, runs the set, uploads and powers off, and schedules its own poweroff at its `ExpiresAt` tag. A `down` dispatch or the hourly reaper destroys it; the reaper takes any forge-perf instance other than `main` that is past `ExpiresAt` or stopped for an hour. A forgotten 12-hour tier 3 campaign costs at most $52.

**Nightly to 500 GB on tier 1** once a spool budget lands on ingot `:main` (fil-forge/ingot#184, `spool_max_bytes`, a draft): one PR sets the budget and the cap, and three runs rebuild the nightly band. Evicted blobs then come back from S3, adding GETs to the NIC.

| Secret | Where | Rotation |
|---|---|---|
| piri's S3 key (IAM user `forge-perf-piri`, usable only through the forge-perf S3 gateway endpoint) | SSM `/forge-perf/piri-s3-*` | 90 days, two keys overlapping; made by hand so it never enters state |
| read-only access to fil-one/storage-qualification: a dedicated GitHub App (Contents: read, installed on that repository alone) | SSM `/forge-perf/harness-app` | the App key yearly, and when someone with access leaves |
| denylist pattern | SSM `/forge-perf/denylist`; secret `PUBLIC_DENYLIST_REGEX` | on change |
| `SLACK_BOT_TOKEN` | repository secret | with the Slack app |
| Grafana Cloud access policy token (writes metrics and traces only) | SSM `/forge-perf/grafana-token` | yearly, and when someone with access leaves |
| GitHub dispatch token (fine-grained, Actions: read and write on forge-perf alone) | EventBridge connection `forge-perf-github-dispatch` | before it expires, and when its owner leaves |

**Alerts.** A boot failure usually means a new `:main` image needs a smelt change; a container restart mid-run is a bug in that service; an integrity failure is reproduced once with `run.sh --set <that set> --series calibration` before anyone blames a PR.

## 11. Later phases

**Dev as deployed** (not built). A 5 to 10 GB drill after each dev deploy becomes its own series: schema v2 adds `dev` to `series` and a `target`. With 2 to 7 windows per run, that series reports the median.

**Tracing.** A 500 GB run makes about 340,000 requests, so a traced run samples a share of them at ingot, and the services it calls follow its decision. Tracing is on by default: each box's settings file sets `TRACE_RATIO=0.1`, so every run traces 10% of its requests, about 0.45 GB of spans for a tier 2 trigger run and 1.1 GB for a nightly. `--trace` on `run.sh` or `campaign.sh` sets another share for a run, and `--trace 0` runs it untraced; paired runs with and without `--trace 0` measure tracing's cost against the noise band. A local run stays untraced. A traced run starts a collector, `forge-perf-otel`, on `forge-network` before the stack boots. The collector is otelcol-contrib pinned in `config/images.lock`, outside smelt's services, so netem never delays it. It stamps the run ID on every span, which spares piri a change to read `OTEL_RESOURCE_ATTRIBUTES`, and writes OTLP JSON into the run directory. After the drill the run scrapes the collector's counters and stops it, so the traces reach the private raw tarball through the collect step before the wipe (docs/runner.md, "Tracing"). The services receive the ratio and run ID through smelt PR 6, which also gives piri a trace endpoint. Turning tracing on is an instrument change. After the record, every run sends its results, and a traced run its spans scrubbed to an allowlist of attributes, to the team's Grafana Cloud stack; the step is best effort and never changes the record (docs/runner.md, "Grafana").

**Manual runs and bisect.** `run.sh --set <file>` runs a committed set as a manual run, series `calibration` unless `--series` names another; experiments (§4) queue one pull request's image against main's set. Some old digests will not boot against current smelt.

## 12. Open questions

| Question | Behavior until decided |
|---|---|
| Should only runs with 20 or more steady windows light a gate? A 2,000 GB tier 3 trigger run at gate 3 has about 16. | any valid run lights a gate |
| Can an `availability_warning` run light a gate? | no |
| Keep the stack after an integrity failure? | wiped |
| Should guppy and indexing-service, off the drill path, trigger runs? | they trigger runs |
| A weekly reference run of `cal-1` to separate host drift from code? | none |
| Does ingot's catalog shipping, with sprue's indexer cleared, back up over 500 GB? | not yet measured, though valid runs of 1,200 GB and more have completed since 2026-09-29 |
| **[unverified]** Whether the Action's pushes count as activity for GitHub's 60-day rule | the page shows when it was last published (§7) |
