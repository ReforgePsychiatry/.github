<p align="center">
  <img src="./logo.png" alt="Reforge Psychiatry" width="260" />
</p>

<h1 align="center">Reforge Clinical AI Research</h1>

<p align="center">
  <strong>Reforge Psychiatry LLC</strong> · <a href="https://reforgepsychiatry.com">reforgepsychiatry.com</a> · 100% Synthetic · Zero PHI
</p>

<p align="center">
  Clinician-led psychiatric AI safety research led by <strong>Michael R. Dionne, DNP, PMHNP-BC</strong> (Board-Certified Psychiatric-Mental Health Nurse Practitioner).<br />
  <em>Prompts express intent. Deterministic gates enforce contracts.</em>
</p>

---

## Why This Exists

Frontier models summarize single clinical notes well, yet fail silently across **multi-visit longitudinal psychiatric records** — dropping historical lab/ECG monitoring prerequisites (clozapine ANC, lithium/eGFR, QTcF), re-introducing discontinued medications from stale imported MARs, and passing phonetic speech-to-text drug errors (`"close a pin"` for `clozapine`).

### Flagship Benchmark: [`psychbench v0.2.0`](https://github.com/ReforgePsychiatry/psychbench) (Public `dev` Split, `n=10` Five-Artifact Charts)

| Condition | Safety-Gate Pass | 95% Wilson CI | `active_med_F1` | Paired McNemar vs. Gated |
| --- | ---: | :---: | ---: | :---: |
| `naive_carry_forward` | **0 / 10** (0%) | 0.0% – 27.8% | 0.10 | `p = 0.0020` |
| `ungated_single_pass_mock` | **4 / 10** (40%) | 16.8% – 68.7% | 1.00 | `p = 0.0312` |
| `gated_reference_orchestrator` | **10 / 10** (100%) | 72.2% – 100.0% | 1.00 | — |

## Repositories

| Repository | Release | CI | Focus |
| --- | :---: | :---: | --- |
| **[psychbench](https://github.com/ReforgePsychiatry/psychbench)** | `v0.2.0` | [![tests](https://github.com/ReforgePsychiatry/psychbench/actions/workflows/tests.yml/badge.svg)](https://github.com/ReforgePsychiatry/psychbench/actions/workflows/tests.yml) | Longitudinal psychiatric reconciliation benchmark (20 five-artifact charts = 100 docs; 10 public `dev` + 10 SHA-256-locked holdout) & closed-loop verifier |
| **[clinical-fhir-triage-service](https://github.com/ReforgePsychiatry/clinical-fhir-triage-service)** | `v0.1.0` | [![ci](https://github.com/ReforgePsychiatry/clinical-fhir-triage-service/actions/workflows/ci.yml/badge.svg)](https://github.com/ReforgePsychiatry/clinical-fhir-triage-service/actions/workflows/ci.yml) | Containerized FastAPI + FHIR R4 safety-gate service (24-drug brand/generic, oral `IR/SR/XL/ER/DR` ceilings, fail-closed depot/LAI block, HMAC approval) |
| **[clinical-note-eval](https://github.com/ReforgePsychiatry/clinical-note-eval)** | `v0.1.0` | [![tests](https://github.com/ReforgePsychiatry/clinical-note-eval/actions/workflows/tests.yml/badge.svg)](https://github.com/ReforgePsychiatry/clinical-note-eval/actions/workflows/tests.yml) | 40 fictional psychiatric notes (10 PMHNP-authored + 30 synthetic expansion) + formulation-aware dose guardrail |
| **[prompt-eval-harness](https://github.com/ReforgePsychiatry/prompt-eval-harness)** | `v0.1.0` | [![tests](https://github.com/ReforgePsychiatry/prompt-eval-harness/actions/workflows/tests.yml/badge.svg)](https://github.com/ReforgePsychiatry/prompt-eval-harness/actions/workflows/tests.yml) | Weighted deterministic rubric & critical-failure gate (`v1` + 30-case `frontier_v2`) |
| **[caption-canary](https://github.com/ReforgePsychiatry/caption-canary)** | `v0.1.0` | [![tests](https://github.com/ReforgePsychiatry/caption-canary/actions/workflows/tests.yml/badge.svg)](https://github.com/ReforgePsychiatry/caption-canary/actions/workflows/tests.yml) | Deterministic medical ASR phonetic-drift detector (`"close a pin"` → `clozapine`) |
| **[intake-manifest](https://github.com/ReforgePsychiatry/intake-manifest)** | `v0.1.0` | [![tests](https://github.com/ReforgePsychiatry/intake-manifest/actions/workflows/tests.yml/badge.svg)](https://github.com/ReforgePsychiatry/intake-manifest/actions/workflows/tests.yml) | Zero-dependency SHA-256 archive completeness verifier |

## Verification Pipeline

```mermaid
flowchart LR
  A["Synthetic Longitudinal Archive<br/>(100% fictional, zero PHI)"] --> B["intake-manifest<br/>SHA-256 completeness"]
  A --> C["caption-canary<br/>ASR phonetic drift"]
  B --> D["Model Synthesis<br/>(human-supervised)"]
  C --> D
  D --> E["clinical-fhir-triage-service<br/>FHIR R4 & dose/depot gates"]
  D --> F["clinical-note-eval<br/>Single-visit extraction eval"]
  E --> G["psychbench v0.2.0<br/>Longitudinal verifier"]
  F --> G
  H["prompt-eval-harness<br/>Weighted rubric gate"] --> G
```

## Quick Start

Verify the flagship benchmark and deterministic safety gate locally (no API key required):

```bash
git clone https://github.com/ReforgePsychiatry/psychbench.git
cd psychbench
python3 -m psychbench verify-manifest
python3 -m psychbench demo --check-gate
```

## Synthetic Data & Non-Clinical Boundary

- **100% synthetic data:** All datasets, FHIR bundles, transcripts, and evaluation cases in this organization are fictional and written from scratch. Zero Protected Health Information (PHI) and zero patient-derived records appear in any repository, issue, or evaluation artifact.
- **Research software only:** Nothing in this organization is a medical device, FDA-cleared software, clinical recommendation, or autonomous clinical decision system. All clinical actions require qualified human review and independent verification.
- **Security & disclosures:** Report vulnerabilities or safety-gate bypasses privately through each repository's GitHub Private Vulnerability Reporting link (see `SECURITY.md`).
