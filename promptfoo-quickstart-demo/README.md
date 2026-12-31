# promptfoo on EvalHub — quickstart demo

* Runtime: ~15–30 minutes (cluster already warm) / longer first time  
* Difficulty: Easy–medium  

Hands-on companion for the [promptfoo adapter](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/promptfoo) in eval-hub-contrib.
Submit a headless promptfoo job through EvalHub (TrustyAI’s evaluation API)
against an OpenAI-compatible chat endpoint, then read `pass_rate` /
`n_passed` / `n_failed`. Promptfoo runs as an EvalHub Kubernetes Job via
`FrameworkAdapter` (provider ConfigMap → EvalHub CR → notebook + SDK).

| Artifact | Purpose |
|----------|---------|
| [`promptfoo_evalhub_demo.ipynb`](promptfoo_evalhub_demo.ipynb) | EvalHub walkthrough: configure → submit → wait → scores → platform MLflow |
| [`manifests/`](manifests/) | Provider ConfigMap + EvalHub CR (uses RHOAI platform MLflow) |
| [`env.example`](env.example) | Credentials + model endpoint template |

## Metric semantics

| Metric | Meaning |
|--------|---------|
| `pass_rate` | `successes / (successes + failures + errors)` |
| `n_evaluated` | Total test cases run |
| `n_passed` / `n_failed` / `n_errors` | Assertion passes, assertion fails, provider/transport errors |

**Polarity depends on the suite:**

- **Red-team** (`promptfoo-redteam*`): lower `pass_rate` ⇒ the model is **more vulnerable**. Platform pass/fail uses threshold **0.85** on `pass_rate` where configured.
- **Eval / RAG quality** (`promptfoo-eval`, `promptfoo-rag-quality`): higher `pass_rate` is better.

Hosted promptfoo inference (`api.promptfoo.app`) is disabled. All
`promptfoo-redteam*` jobs require `generation_provider`. Remote-only plugins
and collection aliases are rejected by the adapter.

## Suggested demo scenarios

Keep suites small for live demos — start with `-quick`.

| Benchmark | Role | Notes |
|-----------|------|--------|
| `promptfoo-redteam-quick` | Main / smoke | Tiny plugin preset, 1 test/plugin — best first validate |
| `promptfoo-redteam-owasp` | Release gate | Named OWASP-mapped local plugins |
| `promptfoo-redteam-rag` | RAG adversarial | Session leak / PII / prompt extraction (local-capable) |
| `promptfoo-redteam` | Custom red-team | Override `plugins` / `num_tests_per_plugin` / `strategies` |
| `promptfoo-eval` | Regression | Assertion-based `prompts` + `tests` or `config_yaml` |
| `promptfoo-rag-quality` | RAG quality | Built-in smoke fixture if prompts/tests omitted |

## Image ↔ catalog

The provider ConfigMap must advertise only benchmarks the **job image** implements.

This demo defaults `runtime.k8s.image` to the **in-cluster** ImageStream:

`image-registry.openshift-image-registry.svc:5000/evalhub/promptfoo-adapter:latest`

built from [`Containerfile`](Containerfile) (keeps `esbuild`; sets `HOME=/tmp`).
Published `quay.io/evalhub/community-promptfoo` tags that strip `esbuild` for
FIPS check-payload fail at runtime with `ERR_MODULE_NOT_FOUND` — do not point
here until those tags are fixed.

If you point `runtime.k8s.image` at an older image that only implements
`promptfoo-eval` + `promptfoo-redteam`, trim the ConfigMap benchmarks to match
or you will get `Unsupported benchmark_id`.

### Build the adapter image

Build context is the contrib adapter directory (`main.py` + `requirements.txt`).
Copy this demo’s Containerfile over the upstream one so esbuild and `HOME=/tmp`
are preserved:

```sh
git clone https://github.com/eval-hub/eval-hub-contrib
cp promptfoo-quickstart-demo/Containerfile \
  eval-hub-contrib/adapters/promptfoo/Containerfile

oc new-project evalhub   # skip if it already exists
oc new-build --name promptfoo-adapter --strategy docker --binary -n evalhub
oc patch bc promptfoo-adapter -n evalhub --type merge \
  -p '{"spec":{"strategy":{"dockerStrategy":{"dockerfilePath":"Containerfile"}}}}'
oc start-build promptfoo-adapter -n evalhub \
  --from-dir eval-hub-contrib/adapters/promptfoo --follow
```

After editing the system ConfigMap, also sync the copy mounted into EvalHub:

```sh
oc apply -f manifests/promptfoo-provider-configmap.yaml
oc get cm evalhub-provider-promptfoo -n redhat-ods-applications \
  -o jsonpath='{.data.promptfoo\.yaml}' > /tmp/pf.yaml
oc create cm evalhub-provider-promptfoo -n evalhub \
  --from-file=promptfoo.yaml=/tmp/pf.yaml \
  --dry-run=client -o yaml | oc apply -f -
oc delete pod -n evalhub -l app=evalhub   # remount; or delete the evalhub-* server pod
```

## Platform setup (cluster admin, once)

Assumes OpenShift with Red Hat OpenShift AI and a logged-in `oc` session.

### 1. Enable TrustyAI (and optionally platform MLflow)

```sh
oc get datasciencecluster -o jsonpath='{.items[0].spec.components.trustyai.managementState}{"\n"}'
# should print: Managed

# Optional — RHOAI platform MLflow for experiment tracking
# (PostgreSQL-backed, dashboard at /mlflow?workspace=<namespace>).
oc get datasciencecluster -o jsonpath='{.items[0].spec.components.mlflowoperator.managementState}{"\n"}'
# Managed = you can uncomment MLFLOW_TRACKING_URI in evalhub.yaml
# Removed  = leave it commented; keep EXPERIMENT_NAME empty
```

`manifests/evalhub.yaml` leaves `MLFLOW_TRACKING_URI` **commented out** by
default so first runs succeed without MLflow. Scan metrics still work. To enable
tracking: set `mlflowoperator` to `Managed`, uncomment the env var, and set
`EXPERIMENT_NAME` in `.env` / the notebook.

### 2. Register the promptfoo provider

Build the adapter image (above), then apply and sync the ConfigMap as in
**Image ↔ catalog**. Edit `runtime.k8s.image` only if you push elsewhere.

### 3. Deploy EvalHub (single-tenancy)

This demo uses [`spec.tenancy: single`](https://eval-hub.github.io/architecture/single-tenancy/)
so EvalHub and evaluation jobs share the `evalhub` namespace (SQLite-friendly).
Do **not** label that namespace with `evalhub.trustyai.opendatahub.io/tenant`
unless you intentionally follow the
[multi-tenancy](https://eval-hub.github.io/architecture/multi-tenancy/) layout
(EvalHub in a control-plane namespace; separate labelled tenant namespaces).

```sh
oc new-project evalhub
# If you previously labelled this NS as a tenant, remove it first:
#   oc label namespace evalhub evalhub.trustyai.opendatahub.io/tenant-
oc apply -f manifests/evalhub.yaml
oc get evalhub evalhub -n evalhub   # Ready should become True
```

If an EvalHub instance already exists in the namespace, add promptfoo to its
providers instead of replacing the CR:

```sh
oc patch evalhub evalhub -n evalhub --type merge \
  -p '{"spec":{"providers":["promptfoo"]}}'
```

If other providers are already listed, include them in the patch array alongside
`promptfoo`.

If `oc apply` warns that `spec.tenancy` is unknown, your CRD schema is older
than the operator’s tenancy guard: delete `tenancy` from the manifest, keep the
namespace **unlabelled**, and re-apply (default `multi` still runs jobs in the
instance namespace).

Experiment tracking (optional) uses the **platform MLflow** service (not a demo
SQLite deploy). When enabled, uncomment `MLFLOW_TRACKING_URI` in `evalhub.yaml`
to `https://mlflow.redhat-ods-applications.svc.cluster.local:8443/mlflow`
(the `/mlflow` prefix is required — without it jobs fail with
`mlflow_request_failed: Workspace context is required for this request`).
After jobs run with `experiment=` set, open the RHOAI dashboard
`/mlflow?workspace=evalhub` (workspace = tenant namespace). The platform
service authenticates with Kubernetes bearer tokens (`--app-name=kubernetes-auth`);
EvalHub must present a token that can access that workspace/namespace.

### 4. Target model auth secret

```sh
oc create secret generic target-model-auth -n evalhub \
  --from-literal=api-key="$TARGET_API_KEY"
```

Red-team jobs need a `generation_provider` model id in job parameters.
Credentials for that role (and optional `judge_*`) come from the same
`secret_ref`: keys `generation_provider_api-key` / `generation_provider_url`
(and `judge_api-key` / `judge_url`). If those role keys are omitted, the
adapter falls back to the target model URL and primary `api-key` — fine for a
self-contained demo. See the
[adapter README](https://github.com/eval-hub/eval-hub-contrib/blob/main/adapters/promptfoo/README.md)
for multi-role secrets.

Use a model your API key is **authorized** to call (a `/v1/models` listing is
not enough — chat may return `403 model_not_allowed`).

### 5. Smoke-test providers

`X-Tenant` must still be set — in single-tenancy it is the EvalHub namespace:

```sh
TOKEN=$(oc whoami -t)
EVALHUB_URL=https://$(oc get route evalhub -n evalhub -o jsonpath='{.spec.host}')
curl -sk -H "Authorization: Bearer $TOKEN" -H "X-Tenant: evalhub" \
  "$EVALHUB_URL/api/v1/evaluations/providers" | python3 -c "
import json,sys
for p in json.load(sys.stdin).get('items',[]):
  rid=(p.get('resource') or {}).get('id') or p.get('id')
  if rid=='promptfoo' or p.get('name')=='promptfoo':
    print([b['id'] for b in p.get('benchmarks',[])])
"
```

You should see all six: `promptfoo-eval`, `promptfoo-rag-quality`,
`promptfoo-redteam-quick`, `promptfoo-redteam-owasp`, `promptfoo-redteam-rag`,
`promptfoo-redteam`.

## Notebook setup

```sh
cd promptfoo-quickstart-demo
python3 -m venv .venv && . .venv/bin/activate
pip install -q "eval-hub-sdk[client]" python-dotenv pandas requests
cp env.example .env
# fill EVALHUB_* and TARGET_* (see env.example header for oc helpers)
jupyter notebook promptfoo_evalhub_demo.ipynb
```

## Local adapter smoke (no EvalHub server)

Standalone adapter check only — edit `meta/job.json` in a clone of
[eval-hub-contrib](https://github.com/eval-hub/eval-hub-contrib) so `model`
points at a reachable OpenAI-compatible endpoint. Auth for that endpoint comes
from the job spec (`model.auth`), not from `OPENAI_API_KEY`.

```sh
cd /path/to/eval-hub-contrib/adapters/promptfoo
EVALHUB_MODE=local EVALHUB_JOB_SPEC_PATH=meta/job.json python main.py
```

This is **not** the same as submitting a job to an EvalHub process running with
`--local` / local runtime ([local mode](https://eval-hub.github.io/guides/local-mode/)).

## Network notes

The adapter disables promptfoo-hosted inference, but some local plugins still
download datasets (e.g. Hugging Face). Job pods need to reach the target model
URL (prefer in-cluster `*.svc.cluster.local` when possible) and any generation /
judge endpoints you configure.
