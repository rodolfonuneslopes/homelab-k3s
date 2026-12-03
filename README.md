# homelab-k3s

[![validate](https://github.com/rodolfonuneslopes/homelab-k3s/actions/workflows/validate.yaml/badge.svg?branch=main)](https://github.com/rodolfonuneslopes/homelab-k3s/actions/workflows/validate.yaml)
[![scan](https://github.com/rodolfonuneslopes/homelab-k3s/actions/workflows/scan.yaml/badge.svg?branch=main)](https://github.com/rodolfonuneslopes/homelab-k3s/actions/workflows/scan.yaml)
[![Trivy findings](https://img.shields.io/badge/trivy-security%20tab-blue)](https://github.com/rodolfonuneslopes/homelab-k3s/security/code-scanning)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](.pre-commit-config.yaml)
[![gitleaks](https://img.shields.io/badge/secrets-gitleaks-blue)](.gitleaks.toml)
[![SOPS](https://img.shields.io/badge/secrets-SOPS%20%2B%20age-blue)](.sops.yaml)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](renovate.json)

[![k3s](https://img.shields.io/badge/k3s-FFC61C?logo=k3s&logoColor=black)](https://k3s.io)
[![Flux CD](https://img.shields.io/badge/GitOps-Flux%20CD-5468FF?logo=flux&logoColor=white)](https://fluxcd.io)
[![Cloudflare Tunnel](https://img.shields.io/badge/ingress-Cloudflare%20Tunnel-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)

GitOps-managed Kubernetes homelab: a [k3s](https://k3s.io) cluster fully
reconciled by [Flux CD](https://fluxcd.io) from this repository. Nothing is
ever `kubectl apply`'d by hand — a merged pull request **is** the deployment,
and a deleted file **is** the teardown.

## Design principles

- **Git is the single source of truth.** Every Flux Kustomization runs with
  `prune: true`: the cluster converges to exactly what's in `main`, including
  removals. Cluster state and its full history are one `git log` away.
- **Broken manifests can't reach the cluster.** CI renders every overlay and
  schema-validates the output on each PR, and a branch ruleset makes the
  green check a merge requirement — `main` accepts no direct pushes, not
  even from me.
- **Secrets live in git too — encrypted.** SOPS + [age](https://age-encryption.org)
  encrypt secret values in place; Flux decrypts them in-cluster. Exactly one
  secret exists outside git: the age private key.
- **Zero open inbound ports.** Public apps are exposed through Cloudflare
  Tunnels — outbound-only connections from the cluster to Cloudflare's edge.
  The home network accepts no inbound traffic.
- **Least privilege by default.** All workloads run as non-root with explicit
  UIDs; my own app runs from a distroless image with a read-only root
  filesystem.
- **Updates are automated, but gated.** Every image is version-pinned; a
  self-hosted Renovate opens PRs to bump images and Helm charts; CI
  validates; a human merges; Flux deploys. Even bots go through the GitOps
  front door.

## Stack

| Layer | Tool |
|---|---|
| Kubernetes | k3s (single node) |
| GitOps engine | Flux CD (kustomize- + helm-controller) |
| Manifest composition | Kustomize (base / overlay) |
| Secrets | SOPS + age, decrypted in-cluster by Flux |
| CI | GitHub Actions — kustomize render + kubeconform on every PR |
| Merge gate | GitHub ruleset on `main`: PR + green `validate` check required |
| Monitoring | kube-prometheus-stack (Prometheus, Grafana, Alertmanager) via HelmRelease |
| Dependency updates | Renovate (self-hosted CronJob; `kubernetes` + `flux` managers) |
| Public ingress | Cloudflare Tunnels (per-app) |
| Internal ingress | Traefik (k3s built-in) |

## Architecture

```mermaid
flowchart LR
    subgraph dev [Change flow]
        PR[Pull request] --> CI[CI: render + schema-validate]
        CI -- green check required --> main[(main branch)]
    end
    subgraph cluster [k3s cluster]
        SC[Flux source-controller] --> KC[Flux kustomize-controller]
        KC -- SOPS decrypt + apply --> W[Workloads]
        KC --> HC[Flux helm-controller]
        HC --> Mon[kube-prometheus-stack]
        R[Renovate CronJob] -. opens PRs .-> PR
    end
    main -- pulled every 1m --> SC
    subgraph edge [Public access]
        U((User)) --> CF[Cloudflare edge]
    end
    CF <-- outbound-only tunnel --> T[cloudflared] --> W
```

## Repository layout

```
clusters/staging/          # Flux entry point: one Kustomization per layer
├── flux-system/           # Flux bootstrap manifests
├── apps.yaml              # → apps/staging        (SOPS decryption enabled)
├── infrastructure.yaml    # → infrastructure/controllers/staging
└── monitoring.yaml        # → monitoring/{controllers,configs}/staging

apps/
├── base/<app>/            # Environment-agnostic: Deployment, Service, PVCs
└── staging/<app>/         # Environment-specific: namespace, tunnel, secrets

infrastructure/controllers/  # Cluster tooling (Renovate)
monitoring/
├── controllers/           # HelmRepository + HelmRelease
└── configs/               # Configuration consumed by the release (secrets)

.github/workflows/         # CI: render all overlays, validate schemas
scripts/check-sops.py      # pre-commit: refuse unencrypted Secrets
```

The **base/overlay** split keeps app manifests environment-agnostic; adding a
production environment means adding overlays, not duplicating bases. The
**controllers/configs** split lets the Helm release and its configuration
reconcile independently.

## How a change reaches the cluster

1. A PR opens. CI renders every Flux overlay (the same kustomize build the
   controller runs in-cluster) and validates the output against Kubernetes
   and Flux CRD schemas with kubeconform. The `main` ruleset blocks merging —
   and direct pushes — until the check is green.
2. The PR merges. Flux's **source-controller** pulls the new commit
   (1-minute interval).
3. The **kustomize-controller** rebuilds each layer: decrypts SOPS secrets
   with the in-cluster age key, renders the overlay, and server-side-applies
   the result. Pruning removes anything deleted from git.
4. For monitoring, the **helm-controller** upgrades the HelmRelease. Drift
   detection reverts out-of-band changes to Helm-managed resources.

## Workload standards

Every workload follows the same rules:

- **Pinned images.** No `:latest` anywhere — an unpinned tag is mutable
  state (a pod reschedule can silently pull a different binary), and
  Renovate can't update what isn't versioned.
- **Resource requests and memory limits** on every container. CPU limits are
  deliberately omitted: CPU is compressible, and quota throttling adds
  latency without protecting anything — while memory is incompressible, so
  leaks are contained by the limit instead of pressuring neighbors.
- **Rollout strategy matches statefulness.** Apps with RWO volumes use
  `Recreate` so a rollout never runs two instances against one volume;
  stateless apps keep `RollingUpdate` for zero-downtime updates.
- **Non-root, no privilege escalation.** All workloads satisfy the Pod
  Security `restricted` profile.

## Dependency updates

A self-hosted Renovate runs hourly as a CronJob in the cluster, with two
managers: `kubernetes` (container images in manifests) and `flux`
(HelmRelease chart versions and the Flux toolkit itself). Updates arrive as
PRs, pass the same CI gate as human changes, and deploy through Flux on
merge — Renovate even updates its own image this way.

## Secrets

Encrypted with SOPS using an age recipient; [`.sops.yaml`](.sops.yaml) scopes
encryption to `data`/`stringData`, so secret *metadata* stays readable in
diffs and PR review while *values* are ciphertext.

Flux decrypts at apply time using the age private key stored in the
`sops-age` secret in `flux-system` — created once at bootstrap and backed up
offline. It is the trust root and the only secret that never touches git.

A forgotten `sops -e` is caught **before the commit exists**, by two
[pre-commit](https://pre-commit.com) hooks (see
[`.pre-commit-config.yaml`](.pre-commit-config.yaml)):

- [`scripts/check-sops.py`](scripts/check-sops.py) — every `Secret` is fully
  SOPS-encrypted; no `secretGenerator`.
- [gitleaks](https://github.com/gitleaks/gitleaks) — credentials anywhere else
  (Helm values, ConfigMaps, env vars). [`.gitleaks.toml`](.gitleaks.toml) adds
  rules for weak, human-chosen passwords and allowlists SOPS ciphertext.

Both run again on pre-push against every commit being pushed, so a commit made
with `--no-verify` is still stopped before it leaves the machine.

Hooks are local, so install them once per clone:

```sh
pipx install pre-commit
pre-commit install --hook-type pre-commit --hook-type pre-push
```

CI re-runs the same pre-push checks over the commits each PR or push adds
(the `secrets` job in [`validate.yaml`](.github/workflows/validate.yaml)). It
cannot keep a secret out of GitHub — it runs after the push — but it reports
one that slipped past the hooks, so it can be rotated.

## Applications

| App | What it is | Exposure |
|---|---|---|
| [alertas](apps/base/alertas/) | My own service (Go binary on a distroless image): IPMA weather warnings for mainland Portugal, with Telegram alerts per concelho | Cloudflare Tunnel |
| [fogos](apps/base/fogos/) | My own service (self-contained static binary on a distroless image) serving Portuguese wildfire incident data | Cloudflare Tunnel |
| [joplin](apps/base/joplin/) | Joplin Server — note sync for the Joplin apps, backed by its own PostgreSQL — plus the Joplin web app under `/web/` ([image](https://github.com/rodolfonuneslopes/joplin-web)) | Cloudflare Tunnel |
| Grafana | Dashboards for the monitoring stack | LAN-only, via Traefik ingress + TLS |

Each public app gets its **own** tunnel with its own credentials: a leaked
credential exposes one service, not the whole lab. Grafana is deliberately
not tunneled — the monitoring stack's admin UI has no business on the public
internet.

## Bootstrap / disaster recovery

The cluster is disposable; the repo is not. Full rebuild:

```sh
# 1. Install k3s
curl -sfL https://get.k3s.io | sh -

# 2. Bootstrap Flux against this repository
flux bootstrap github \
  --owner=rodolfonuneslopes --repository=homelab-k3s \
  --branch=main --path=clusters/staging --personal

# 3. Restore the age key (the one manual secret)
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=/path/to/backup/age.agekey
```

Flux reconciles everything else — namespaces, apps, tunnels, monitoring — in
minutes.
