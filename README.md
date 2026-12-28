# Local ArgoCD UI

After creating the k3d cluster with `./cluster.sh` and installing ArgoCD with
`./argocd.sh`, open **http://localhost:8080** once ArgoCD has deployed Traefik
and synced its HTTPRoute. No port-forward or hosts-file entry is needed.
The existing `argocd.pukarsubedi.com` route remains available.

Log in as `admin`; retrieve the initial password with `./argocd.sh password`.
Run `./argocd.sh status` to see the pods, Applications, and local URL.

If you created the cluster with a custom `HTTP_PORT`, pass the same value to
`argocd.sh`, for example `HTTP_PORT=9080 ./argocd.sh status`. This setting
reports the existing host port; it does not change the cluster's port mapping.

The localhost rule lives in `bootstrap/argocd-values.yaml`, shared by bootstrap
and ArgoCD self-management. Commit and push changes to the GitOps `main` branch
so ArgoCD reconciliation preserves them on an existing cluster.

Local access uses plain HTTP and bypasses any Cloudflare Access policy on the
public hostname; ArgoCD authentication still applies. The rule matches the
`localhost` hostname but does not restrict network access to loopback:
`cluster.sh` currently publishes Traefik's ports on all host interfaces.

## Gateway API

Traefik serves the Gateway API: `clusters/homelab/gateway-api.yaml` installs the
standard CRDs, and `clusters/homelab/traefik.yaml` creates the shared Gateway
`traefik-gateway` in the `traefik` namespace, with an HTTP listener `web` on
Service port 80 that accepts routes from every namespace. Apps expose themselves
with an HTTPRoute in their own namespace:

```yaml
parentRefs:
  - name: traefik-gateway
    namespace: traefik
    sectionName: web
hostnames:
  - my-app.pukarsubedi.com
```

Keep the CRD version in `gateway-api.yaml` on the one the Traefik chart supports
(see its README) when upgrading Traefik. `argocd.sh install` installs the same
CRDs before ArgoCD, because ArgoCD's own HTTPRoute needs them. Traefik's Ingress
provider stays enabled, so Ingresses keep working too.

Traefik Middlewares attach to a route with an `ExtensionRef` filter (`group:
traefik.io`, `kind: Middleware`) and must be in the route's namespace; see
`clusters/homelab/prometheus.yaml`.

## Homelab Dashboard

The root Argo CD Application deploys Dashboard into the `dashboard` namespace
with an HTTPRoute for `dashboard.pukarsubedi.com`. Commit and push the
change to the GitOps `main` branch for Argo CD to sync it.

The Cloudflare Tunnel is remotely managed. Configure its public hostname
`dashboard.pukarsubedi.com` to route to
`http://traefik.traefik.svc.cluster.local:80`, preserving the original Host
header, and configure its DNS record. Cloudflare terminates public HTTPS;
the Gateway itself serves HTTP.

Dashboard exposes cluster state without authentication. A Cloudflare Access
policy can protect the public hostname, but direct access to the published
Traefik port bypasses it. Restrict network access to that port separately.

## Jenkins

The root Argo CD Application deploys the official Jenkins Helm chart to the
`jenkins` namespace. Before syncing it on an existing cluster, run
`bash ./argocd.sh jenkins` to create the namespace and an admin Secret if
missing. Fresh installs do this in `bash ./argocd.sh install`. Commit and push
the GitOps changes to `main` for Argo CD to pick them up.

Configure the remotely managed Cloudflare Tunnel and DNS for
`jenkins.pukarsubedi.com`, pointing the tunnel hostname to
`http://traefik.traefik.svc.cluster.local:80` and preserving the Host header.
Cloudflare terminates HTTPS; restrict direct access to the plain HTTP Traefik
port. Jenkins requires login, but all logged-in users have administrator
permissions; do not enable public signup or add untrusted users.

Log in as `admin` with the password stored outside Git:

```sh
kubectl --context k3d-homelab -n jenkins get secret jenkins-admin \
  -o jsonpath='{.data.jenkins-admin-password}' | base64 -d
echo
```

Jenkins Configuration as Code uses this Secret to configure the admin account.
Keep the Secret and Jenkins home backed up securely; changing the password in
the UI alone may be overwritten by configuration reloads or restarts.

Builds run on ephemeral Kubernetes agent pods, not on the controller. The
default agent has no Kubernetes API token, but trusted pipeline authors can
define pod templates and execute code with the controller's pod-creation
privileges in the Jenkins namespace. Do not run untrusted pipelines or store
unrelated Secrets there. Add build tools via appropriate agent images or pod
templates; the default agent is not a Docker build environment.

Jenkins home uses a 10 GiB `local-path` PVC, retained when the Application is
pruned or deleted. This is not a backup: node loss or deleting the k3d cluster
can destroy its data.

## Homelab Observability

The root Argo CD Application manages Grafana, Prometheus, Loki, and the
OpenTelemetry Collector in the `observability` namespace. On an existing
cluster, run `bash ./argocd.sh observability` before syncing the new apps from
GitOps `main`. It creates the namespace and generates the Grafana admin
Secret if missing, without replacing existing credentials. Fresh installs
do this as part of `bash ./argocd.sh install`.

Grafana and Prometheus have HTTPRoutes at
`https://grafana.pukarsubedi.com` and `https://prometheus.pukarsubedi.com`.
In the remotely managed Cloudflare Tunnel, publish both hostnames to
`http://traefik.traefik.svc.cluster.local:80`, preserving the original Host
header, and configure their DNS records. Cloudflare terminates public TLS;
restrict direct access to the plain HTTP Traefik port.

Grafana uses its own login. Prometheus uses Traefik Basic Auth. Create its
Secret before opening the route; Traefik won't serve it without the Secret.
`htpasswd` prompts for a separate, strong password:

```sh
htpasswd -nB prometheus | \
  kubectl --context k3d-homelab -n observability \
    create secret generic prometheus-ingress-auth --from-file=users=/dev/stdin
```

Sign in to Prometheus as `prometheus` and only send credentials over HTTPS.
Cloudflare Access can further restrict who reaches either hostname.

For Grafana, log in as `admin`. Retrieve the initial password with:

```sh
kubectl --context k3d-homelab -n observability get secret grafana-admin \
  -o jsonpath='{.data.admin-password}' | base64 -d
echo
```

Grafana comes with both data sources configured. In **Explore**, query `up`
in Prometheus or `{k8s_namespace_name="argocd"}` in Loki. Prometheus scrapes
Kubernetes targets, node-exporter, and kube-state-metrics. The Collector
ships container logs to Loki and accepts application logs and metrics over
OTLP (`opentelemetry-collector.observability.svc.cluster.local:4317` for
gRPC or `http://opentelemetry-collector.observability.svc.cluster.local:4318`
for HTTP). Traces are not collected; no trace backend is installed. The
Collector, Loki, and direct access to the Prometheus Service remain internal
and unauthenticated.

Grafana, Prometheus, and Loki use k3s `local-path` volumes. Prometheus and Loki
retain up to seven days of data, with an additional 8 GB retention size limit
for Prometheus. This is a single-cluster setup without high availability or
backups; monitor node disk usage, especially for Loki, whose retention is
time-based. Deleting the k3d cluster can delete the stored data.

## Speech-to-text (Whisper)

The root Argo CD Application deploys a shared [speaches](https://speaches.ai)
server (faster-whisper on CPU) into the `whisper` namespace from
`infrastructure/whisper/`. Any service in the cluster can use its
OpenAI-compatible API at `http://whisper.whisper.svc.cluster.local:8000`, for
example `POST /v1/audio/transcriptions` or the realtime WebSocket. llm-chat's API
uses it through `STT_URL` in `clusters/homelab/llm-chat.yaml`.

An init container downloads every model listed in the Deployment's `MODELS`
into the `whisper-models` volume on first start; the server then runs offline
and only serves those models. To add a model, append it to `MODELS` and push.
The first sync pulls a ~3.4 GB image and downloads the model, so the pod can
take several minutes to become ready.

There is one replica, and each active transcription uses about one CPU core.
The Service has no ingress and speaches has no authentication; keep it
cluster-internal. To test it from your machine:

```sh
kubectl --context k3d-homelab -n whisper port-forward svc/whisper 8000:8000
curl -F file=@speech.wav -F model=Systran/faster-distil-whisper-small.en \
  http://localhost:8000/v1/audio/transcriptions
```

## LLM server (Ollama)

The root Argo CD Application deploys a shared [Ollama](https://ollama.com)
server (CPU) into the `ollama` namespace from `infrastructure/ollama/`. Any
service in the cluster can use it at
`http://ollama.ollama.svc.cluster.local:11434`, through the Ollama API
(`POST /api/chat`) or the OpenAI-compatible API (`POST /v1/chat/completions`).

An init container pulls every model listed in the Deployment's `MODELS`
(space-separated, currently `llama3.2:3b embeddinggemma`) into the `ollama-models` volume if
it isn't there yet. To add a model, append it to `MODELS` and push; removing
a model from `MODELS` does not delete it from the volume. The first sync pulls
a ~3.4 GB image and the model, so the pod can take several minutes to become
ready. cloned-chat's backend uses it through `LLM_MODELS` and `OLLAMA_HOST` in
`apps/cloned-chat/values.yaml`.

The same backend configuration sets `EMBEDDING_PROVIDER=ollama`,
`EMBEDDING_MODEL=embeddinggemma`, `EMBEDDING_DIMENSIONS=768`, and
`EMBEDDING_OLLAMA_URL=http://ollama.ollama.svc.cluster.local:11434` for its internal
LangChain embedding service. These are independent of the selected chat model.
EmbeddingGemma requires Ollama 0.11.10 or newer (the pinned image already satisfies this).
This establishes embeddings only; it does not enable memory storage or retrieval.
Adding the model restarts the single-replica server and downloads it on the next sync,
briefly interrupting Ollama chat requests. The existing one-loaded-model limit remains
unchanged; alternating chat and embedding requests will reload models.

There is one replica that keeps one model loaded in memory and serves one
request at a time; a 3B model needs about 3 GiB of memory and several CPU
cores for usable speed. The Service has no ingress and Ollama has no
authentication; keep it cluster-internal. To test it from your machine:

```sh
kubectl --context k3d-homelab -n ollama port-forward svc/ollama 11434:11434
curl http://localhost:11434/api/chat \
  -d '{"model": "llama3.2:3b", "messages": [{"role": "user", "content": "Hi"}], "stream": false}'
curl http://localhost:11434/api/embed \
  -d '{"model": "embeddinggemma", "input": ["Example document"], "dimensions": 768}'
```

## Kubernetes MCP server

`clusters/homelab/kubernetes-mcp-server.yaml` deploys
[kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) from
its upstream Helm chart (`oci://ghcr.io/containers/charts/kubernetes-mcp-server`)
into the `mcp` namespace. It gives AI agents read-only cluster tools (list pods,
read logs, events, resources) over MCP Streamable HTTP at
`http://kubernetes-mcp-server.mcp.svc.cluster.local:8080/mcp`. cloned-chat's
backend uses it through `KUBERNETES_MCP_URL` in `apps/cloned-chat/values.yaml`.

Access is read-only twice over. Its ServiceAccount is bound to the built-in
`view` ClusterRole plus a `read-cluster` ClusterRole for nodes, namespaces,
events and CRDs, so it can't read Secrets or change anything. The server also
runs with `read_only = true`, the `core` and `config` toolsets only, and denies
Secrets. To grant more, add rules to `rbac.extraClusterRoles` in the
Application.

The server has no authentication, so it has no route, and the NetworkPolicy in
`infrastructure/kubernetes-mcp-server/` only admits cloned-chat's backend pods.
To let another app use it, add that app to the policy. To test it from your
machine (port-forwarding bypasses the policy):

```sh
kubectl --context k3d-homelab -n mcp port-forward svc/kubernetes-mcp-server 8002:8080
curl http://localhost:8002/mcp -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

## Onboarded applications

Apps built from [template-chat](https://github.com/pslabs2/template-chat), or any
repo whose images are published by the `cd-*` workflows, are onboarded by the
[`onboard-app`](https://github.com/pslabs2/workflows/blob/main/.github/workflows/onboard-app.yaml)
reusable workflow. It commits two files straight to `main`:

- `apps/<app>/values.yaml`: values for the shared chart `charts/app`
- `clusters/homelab/<app>.yaml`: the app's Argo CD Application, deployed into the
  `<app>` namespace

The root Application picks up the new Application on its next sync.

`charts/app` creates a Deployment, a Service and an optional HTTPRoute (`route`,
attached to `traefik-gateway`) or Ingress (`ingress`) for every entry under
`components`, named after the component. Deploy one app per
namespace. Containers run as non-root with a read-only root filesystem and no
capabilities; each path in `writablePaths` gets an `emptyDir`. Every app uses the chart
from `main`, so chart changes roll out to all onboarded apps at once. See
`charts/app/values.yaml` for every option.

After onboarding, these files are the source of truth. To deploy a new image,
update `image.tag` and `image.digest` in `apps/<app>/values.yaml` and push.
Template-chat apps get an Ingress for `<app>.localhost` by default. To use the
Gateway instead, replace the component's `ingress` with `route` (same `enabled`,
`host` and `path` keys; `pathType` is `PathPrefix` or `Exact`). For a public
hostname, set the host and route it through the Cloudflare Tunnel as described
for Dashboard above. Put secrets in a Secret in the app's namespace and
reference it with `envFrom` or `extraEnv`.

To remove an app, delete both files and push. The Application's finalizer deletes
its resources; the namespace stays.

# cloned-chat PostgreSQL

`clusters/homelab/cloned-chat-postgres.yaml` deploys the Helm chart at
`charts/cloned-chat-postgres` into the `cloned-chat` namespace. The PostgreSQL 17 Alpine
image includes pgvector, built from the pinned upstream release by
`.github/workflows/build-cloned-chat-postgres.yaml`. On each successful Argo CD sync, a
PostSync job idempotently creates the `vector` extension in the `chat` database. Its
ClusterIP-only service has a 10 GiB `local-path` PVC, retained when the Argo application is
pruned or deleted. A PVC is not a backup and does not protect against node/disk loss.
The workflow publishes to GHCR after changes reach `main`; make the package public after its
first publish so the cluster can pull it without registry credentials.

Before merging/syncing this configuration, create the namespace and provision the
`cloned-chat-db` Secret outside Git. It must contain `POSTGRES_PASSWORD` and `DATABASE_URL`;
the URL is `postgresql+asyncpg://chat:<url-encoded-password>@cloned-chat-postgres.cloned-chat.svc.cluster.local:5432/chat`.
The URL password must match `POSTGRES_PASSWORD`. Use a protected env file with
`kubectl -n cloned-chat create secret generic cloned-chat-db --from-env-file=/secure/path/db.env`.
These credentials initialize the database only on first creation; rotating the secret alone does
not change the existing database password.

Wait for PostgreSQL to become ready before deploying the matching cloned-chat backend image;
that image runs Alembic migrations before serving traffic. The backend has no authentication:
protect its entire public origin with Cloudflare Zero Trust Access and prevent origin bypass.

## cloned-chat knowledge access

`apps/cloned-chat/values.yaml` explicitly disables knowledge retrieval with
`KNOWLEDGE_RETRIEVAL_ENABLED: "false"` and `KNOWLEDGE_COLLECTIONS: ""`. These settings can deploy
before or after the agentic RAG application update: older images ignore the new variables, while
new images also deny retrieval by default. No image, database, secret, PVC or Ollama preload
changes are needed. Syncing the environment changes rolls the backend pods.

To enable retrieval, first deploy the RAG-capable backend and ingest reviewed documents with the
configured embedding model. Then submit a separate GitOps change setting
`KNOWLEDGE_RETRIEVAL_ENABLED: "true"` and `KNOWLEDGE_COLLECTIONS` to a comma-separated list of exact
approved collection names. Empty lists deny all access; no wildcard matching is supported.
Only approve complete documents and source metadata safe for **everyone** with application access.
The application has no per-user isolation. Retrieved excerpts are also sent to the selected chat
provider (currently Gemini by default), not only the local Ollama embedding service.

`KNOWLEDGE_TOP_K`, `KNOWLEDGE_MIN_SIMILARITY` and `KNOWLEDGE_MAX_CONTEXT_CHARS` configure agent
search limits, initially 5 matches, 0.5 minimum cosine similarity and 4000 content characters.
The backend independently enforces the collection allowlist for all retrieval callers, including
the administrative search CLI, and registers no knowledge tool when disabled or unapproved.
Ingestion and deletion do not require enabling search. Remove approval or disable retrieval
through GitOps to stop future searches; this does not remove previously saved answers.
