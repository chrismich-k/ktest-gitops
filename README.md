# ktest-gitops

Config base and example Argo CD manifests for the ktest project: a React
frontend, a FastAPI backend (balancing cost charts on Trino) and the
Dagster code locations that import and model the data, all from
[ktest-app](https://github.com/chrismich-k/ktest-app).

```
apps/
  ktest-frontend/
    base/              Deployment, Service, Ingress (/)
    overlays/demo/     example environment
  ktest-api/
    base/              Deployment, Service, Ingress (/api)
    overlays/demo/     example environment
  ktest-networkpolicy/
    base/              denies all traffic frontend and API do not need
  dagster-code-location/
    base/              Deployment, Service of one code location (gRPC)
    overlays/demo-*/   smard, tradinghub_eu, dataware
  dagster-workspace/
    overlays/demo/     workspace.yaml: one entry per code location
  dagster-pool-limits/
    base/              Job setting the concurrency pool limits (Argo CD hook)
    overlays/demo/     pool-limits.txt: one "<pool> <limit>" per line
  mein-sonnenstrom-api/
    base/              Deployment, Service, Ingresses (/api, /api/me with login)
  mein-sonnenstrom-anker/
    base/              CronJob sending the energy of an Anker Solarbank
  mein-sonnenstrom-db/
    base/              its Postgres (CloudNativePG) with backup to S3
  oauth2-proxy-app/
    base/              end-user login of one app: oauth2-proxy (/oauth2),
                       forwardAuth Middleware
  traefik-rate-limit/
    base/              Middleware limiting the requests per client
  traefik-hsts/
    base/              Middleware sending Strict-Transport-Security
  keycloak-config-cli/
    base/              Job applying a Keycloak realm from files (Argo CD hook)
argocd/
  *.yaml.example       Argo CD Applications for the demo overlays
```

The bases contain nothing environment-specific: no namespace, placeholder
image names (`ktest-frontend`, `ktest-api`) and the placeholder host
`ktest.invalid`. An overlay sets all of these.

## Set it up for your cluster

Requirements:

- Kubernetes with an ingress controller, Argo CD and optionally
  cert-manager for TLS, e.g. a cluster set up with
  [hetzner-k3s-hybrid-cluster](https://github.com/chrismich-k/hetzner-k3s-hybrid-cluster)
- for the API: Trino with the views it reads (`api_*`, e.g. in schema
  `dataware_api`). They are created by the dbt assets of the `dataware`
  Dagster code location, from the data the `tradinghub_eu` and `smard`
  code locations import into Iceberg tables.
- for the code locations: Dagster installed with the official Helm chart
  (K8sRunLauncher), reading its workspace from the ConfigMap
  `dagster-workspace` (see `apps/dagster-workspace/overlays/demo`), an
  Iceberg REST catalog with S3 storage and, for dbt, Trino.

1. Fork or copy this repository.
2. Adjust `apps/*/overlays/demo/kustomization.yaml` (values marked
   `CHANGE`): namespace, images, host, ingress class, cert-manager issuer
   and the API's Trino connection. Frontend and API use the same namespace
   and host. For more environments copy `demo` to e.g. `staging`.
3. Create the Trino credentials of the API in that namespace; they do not
   belong into git as plain text:

   ```sh
   kubectl create namespace ktest-demo
   kubectl -n ktest-demo create secret generic api-trino \
     --from-literal=API_TRINO_USER=... \
     --from-literal=API_TRINO_PASSWORD=...
   ```

   To manage them in git instead, encrypt them, e.g. with
   [SOPS](https://github.com/getsops/sops) and
   [KSOPS](https://github.com/viaduct-ai/kustomize-sops) in a separate
   private repository with its own Argo CD Application.
4. Check the rendered manifests: `kustomize build apps/ktest-api/overlays/demo`
5. Copy `argocd/*.yaml.example` to `.yaml`, set your repository URL and
   apply them: `kubectl apply -f argocd/ktest-demo-frontend.yaml -f argocd/ktest-demo-api.yaml`

## Dagster code locations

The base `apps/dagster-code-location/base` runs one code location
(`dagster api grpc`); an overlay per code location sets its name
(`namePrefix: <name>-` plus the label `app.kubernetes.io/instance`), the
image and a ConfigMap with `DAGSTER_MODULE_NAME` and its settings. The run
Jobs the K8sRunLauncher starts get the same image, ConfigMap and Secret
(container context). Each code location needs its credentials as Secret
`<name>-code-location-env` in the Dagster namespace, the keys are listed
at the top of its overlay:

```sh
kubectl -n dagster create secret generic smard-code-location-env \
  --from-literal=SMARD_S3_ACCESS_KEY_ID=... \
  --from-literal=SMARD_S3_SECRET_ACCESS_KEY=...
```

The workspace (`apps/dagster-workspace`) is declared as a whole, with an
entry per code location; it gets its own Application.

The concurrency pool limits (`apps/dagster-pool-limits`) are stored in the
Dagster instance's database, not in its config; Dagster only offers a
default limit for all pools in `dagster.yaml`. The base sets them with
`dagster instance concurrency set` from a Job that Argo CD runs as PostSync
hook, so the list in `pool-limits.txt` is applied after every sync. Pools
missing from the list keep their limit; removing a pool there does not
remove its limit.

## Apps with a user login

An app whose users log in (e.g. meinSonnenstrom: frontend from the
`ktest-frontend` base, API from `mein-sonnenstrom-api`) gets in its own
namespace:

- its own Keycloak realm, applied by `keycloak-config-cli` after every
  sync (realm files in the overlay, secrets via `$(env:NAME)` from a
  Secret); it needs a client in the master realm allowed to create realms
- its own `oauth2-proxy-app` under `/oauth2` on the app's host, with a
  host-only session cookie that holds the tokens (none reaches the
  browser's JavaScript)
- its forwardAuth Middleware on the Ingress of the routes that need a
  login (`/api/me`); the API validates the passed access token itself

The headers of each base list what an overlay must set.

## Rate limit and HSTS

With Traefik as ingress controller an overlay can add the bases
`traefik-rate-limit` (for an API) and `traefik-hsts` (for a frontend) to its
`resources` and reference their Middlewares from its Ingress. Both are
optional and not part of the other bases, which work with any ingress
controller. The headers of the two bases list what an overlay must set.

## Network policies

`ktest-networkpolicy` denies all traffic in the namespace of frontend and API
except what they need: requests from the ingress controller, the API's DNS
and HTTPS to Trino, and cert-manager's HTTP-01 solver. It is optional and
applies to every pod of the namespace, so do not use it where other apps run
as well.

## Use the bases from a separate repository

Instead of copying the bases, a (private) repository with only your
overlays can reference them as a remote base, pinned to a tag:

```yaml
resources:
  - https://github.com/chrismich-k/ktest-gitops//apps/ktest-api/base?ref=v0.1.0
```
