# PyRIT on EvalHub — quickstart demo

* Runtime: ~20–40 minutes (cluster already warm) / longer first time  
* Difficulty: Easy–medium  

Hands-on companion for the [PyRIT adapter](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/pyrit) in eval-hub-contrib.
Submit a headless `pyrit_scan` job through EvalHub (TrustyAI’s evaluation API)
against an OpenAI-compatible chat endpoint, then read `pass_rate` /
`attack_success_rate`.

This follows the same shape as the [RAGAS EvalHub demo](https://github.com/trustyai-explainability/trustyai-llm-demo/tree/main/rag-eval-evalhub-demo)
(provider ConfigMap → EvalHub CR → notebook + SDK), not the Garak KFP client
package — PyRIT runs as an EvalHub Kubernetes Job via `FrameworkAdapter`.

| Artifact | Purpose |
|----------|---------|
| [`pyrit_evalhub_demo.ipynb`](pyrit_evalhub_demo.ipynb) | EvalHub walkthrough (RAGAS-demo style): configure → submit → wait → scores → MLflow |
| [`manifests/`](manifests/) | Provider ConfigMap, EvalHub CR, optional MLflow |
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

### 1. Enable TrustyAI

```sh
oc get datasciencecluster -o jsonpath='{.items[0].spec.components.trustyai.managementState}'
# should print: Managed
```

### 2. Register the PyRIT provider

Edit `manifests/pyrit-provider-configmap.yaml` if you need a different
`runtime.k8s.image`, then:

```sh
# Operator namespace: redhat-ods-applications (RHOAI) or opendatahub (ODH)
oc apply -f manifests/pyrit-provider-configmap.yaml
```

Catalog auto-sync from contrib merge is **RHAIRFE-3603** — demos apply the
ConfigMap manually (same as the RAGAS EvalHub demo).

### 3. Deploy EvalHub (tenant)

```sh
oc new-project evalhub
oc label namespace evalhub evalhub.trustyai.opendatahub.io/tenant=true
oc apply -f manifests/evalhub.yaml
```

Optional experiment tracking:

```sh
oc apply -n evalhub -f manifests/mlflow.yaml
```

### 4. Target model auth secret

```sh
oc create secret generic target-model-auth -n evalhub \
  --from-literal=api-key="$TARGET_API_KEY"
```

Optional attacker / scorer role keys on the same (or another) secret — see
adapter README. If omitted, PyRIT self-grades on the target.

### 5. Smoke-test providers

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

## Local adapter smoke (no EvalHub)

Needs a reachable OpenAI-compatible endpoint in eval-hub-contrib `adapters/pyrit/meta/job.json`:

```sh
cd /path/to/eval-hub-contrib/adapters/pyrit  # clone of eval-hub/eval-hub-contrib
EVALHUB_MODE=local EVALHUB_JOB_SPEC_PATH=meta/job.json \
  OPENAI_API_KEY=... python main.py
```

## Network notes

PyRIT opens outbound HTTPS at startup (dataset loading). Running without
egress has not been tested. Job pods need to reach the target model URL
(prefer in-cluster `*.svc.cluster.local` when possible).
