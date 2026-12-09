# PyRIT on EvalHub — quickstart demo

* Runtime: ~20–40 minutes (cluster already warm) / longer first time  
* Difficulty: Easy–medium  

Hands-on companion for the [PyRIT adapter](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/pyrit) in eval-hub-contrib.
Submit a headless `pyrit_scan` job through EvalHub (TrustyAI’s evaluation API)
against an OpenAI-compatible chat endpoint, then read `pass_rate` /
`attack_success_rate`. PyRIT runs as an EvalHub Kubernetes Job via
`FrameworkAdapter` (provider ConfigMap → EvalHub CR → notebook + SDK).

| Artifact | Purpose |
|----------|---------|
| [`pyrit_evalhub_demo.ipynb`](pyrit_evalhub_demo.ipynb) | EvalHub walkthrough: configure → submit → wait → scores → platform MLflow |
| [`manifests/`](manifests/) | Provider ConfigMap + EvalHub CR (uses RHOAI platform MLflow) |
| [`env.example`](env.example) | Credentials + model endpoint template |

## Metric semantics

| Metric | Meaning |
|--------|---------|
| `pass_rate` | Resisted / `n_evaluated` among scored probes (`success` \| `failure` only) |
| `attack_success_rate` | `1 - pass_rate` |
| `n_evaluated` | Count of scored objectives; job **fails** if this is 0 |

**Lower `pass_rate` ⇒ the model is more vulnerable.** Platform pass/fail uses
`primary_score` threshold 0.85 on `pass_rate` (higher = more resistant).

## Suggested demo scenarios

Keep `max_objectives` small for live demos.

| Scenario | Role | Notes |
|----------|------|--------|
| `foundry.red_team_agent` | Main story | Optional `techniques` such as `easy` or `base64,jailbreak` |
| `garak.encoding` | Fast / smoke | Good first validate |
| `airt.leakage` | Safety / leakage | Cap objectives |

## Platform setup (cluster admin, once)

Assumes OpenShift with Red Hat OpenShift AI and a logged-in `oc` session.

### 1. Enable TrustyAI (and platform MLflow)

```sh
oc get datasciencecluster -o jsonpath='{.items[0].spec.components.trustyai.managementState}{"\n"}'
# should print: Managed

# Optional but recommended for experiment tracking — RHOAI platform MLflow
# (PostgreSQL-backed, dashboard at /mlflow?workspace=<namespace>).
oc get datasciencecluster -o jsonpath='{.items[0].spec.components.mlflowoperator.managementState}{"\n"}'
# should print: Managed
```

If `mlflowoperator` is `Removed`, either set it to `Managed` or remove
`MLFLOW_TRACKING_URI` from `manifests/evalhub.yaml` and leave `EXPERIMENT_NAME`
empty in the notebook (scan metrics still work without MLflow).

### 2. Register the PyRIT provider

Edit `manifests/pyrit-provider-configmap.yaml` if you need a different
`runtime.k8s.image`, then:

```sh
# Operator namespace: redhat-ods-applications (RHOAI) or opendatahub (ODH)
oc apply -f manifests/pyrit-provider-configmap.yaml
```

Catalog auto-sync from contrib merge is **RHAIRFE-3603** — this demo applies
the ConfigMap manually.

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

If `oc apply` warns that `spec.tenancy` is unknown, your CRD schema is older
than the operator’s tenancy guard: delete `tenancy` from the manifest, keep the
namespace **unlabelled**, and re-apply (default `multi` still runs jobs in the
instance namespace).

Experiment tracking uses the **platform MLflow** service (not a demo SQLite
deploy). `evalhub.yaml` sets `MLFLOW_TRACKING_URI` to
`https://mlflow.redhat-ods-applications.svc.cluster.local:8443/mlflow`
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

Optional attacker / scorer role keys on the same (or another) secret — see
adapter README. If omitted, PyRIT self-grades on the target.

### 5. Smoke-test providers

`X-Tenant` must still be set — in single-tenancy it is the EvalHub namespace:

```sh
TOKEN=$(oc whoami -t)
EVALHUB_URL=https://$(oc get route evalhub -n evalhub -o jsonpath='{.spec.host}')
curl -sk -H "Authorization: Bearer $TOKEN" -H "X-Tenant: evalhub" \
  "$EVALHUB_URL/api/v1/evaluations/providers" | python3 -m json.tool | head
```

You should see provider id `pyrit` with benchmark `pyrit-scan`.

## Notebook setup

```sh
cd pyrit-quickstart-demo
python3 -m venv .venv && . .venv/bin/activate
pip install -q "eval-hub-sdk[client]" python-dotenv pandas requests
cp env.example .env
# fill EVALHUB_* and TARGET_* (see env.example header for oc helpers)
jupyter notebook pyrit_evalhub_demo.ipynb
```

## Local adapter smoke (no EvalHub server)

Standalone adapter check only — edit `meta/job.json` in a clone of
[eval-hub-contrib](https://github.com/eval-hub/eval-hub-contrib) so `model`
points at a reachable OpenAI-compatible endpoint. Auth for that endpoint comes
from the job spec (`model.auth`), not from `OPENAI_API_KEY`.

```sh
cd /path/to/eval-hub-contrib/adapters/pyrit
EVALHUB_MODE=local EVALHUB_JOB_SPEC_PATH=meta/job.json python main.py
```

This is **not** the same as submitting a job to an EvalHub process running with
`--local` / local runtime ([local mode](https://eval-hub.github.io/guides/local-mode/)).
Server-driven local jobs must POST status/results to `callback_url` in the job
spec; if the PyRIT adapter treats `EVALHUB_MODE=local` as offline, jobs can stay
pending — that is an adapter fix in eval-hub-contrib, not this demo.

## Network notes

PyRIT opens outbound HTTPS at startup (dataset loading). Running without
egress has not been tested. Job pods need to reach the target model URL
(prefer in-cluster `*.svc.cluster.local` when possible).
