# Reforge Clinical AI Research

**Reforge Psychiatry LLC** · [reforgepsychiatry.com](https://reforgepsychiatry.com)

Clinician-led research developing **deterministic safety gates**, **longitudinal psychiatric benchmarks**, and **human-supervised clinical AI verification** — led by **Michael R. Dionne, DNP, PMHNP-BC** (Doctor of Nursing Practice, Board-Certified Psychiatric-Mental Health Nurse Practitioner).

## Research Thesis

Frontier language models handle isolated clinical notes well, yet fail silently across multi-encounter longitudinal psychiatric charts — dropping historical monitoring prerequisites (clozapine ANC, lithium serum levels and eGFR, QTcF thresholds), mis-resolving hospital discharge tapers against stale imported medication lists, and propagating phonetic speech-to-text drug substitutions (`"close a pin"` for `clozapine`).

Our focus is separating probabilistic synthesis from deterministic guarantees: **prompts express intent; scripts enforce contracts.**

## Architecture

```mermaid
flowchart LR
  A["Synthetic Longitudinal Archive\n(100% fictional, zero PHI)"] --> B["intake-manifest\nSHA-256 completeness"]
  A --> C["caption-canary\nASR phonetic drift"]
  B --> D["Frontier Model Synthesis\n(human-supervised)"]
  C --> D
  D --> E["clinical-fhir-triage-service\nFHIR R4 & dose/formulation gates"]
  D --> F["clinical-note-eval\nSingle-encounter extraction eval"]
  E --> G["psychbench v0.2.0\nLongitudinal safety verifier"]
  F --> G
  H["prompt-eval-harness\nWeighted rubric & critical gate"] --> G
```

## Repositories

| Repository | Release | Purpose |
| --- | --- | --- |
| **[psychbench](https://github.com/ReforgePsychiatry/psychbench)** | `v0.2.0` | Longitudinal psychiatric record reconciliation benchmark: 20 five-artifact fictional charts (100 clinical documents across 10 public `dev` + 10 SHA-256-locked holdout charts) with parameterized clinical invariant verifier (`verify_model_output()`). |
| **[clinical-fhir-triage-service](https://github.com/ReforgePsychiatry/clinical-fhir-triage-service)** | `v0.1.0` | Containerized FastAPI + FHIR R4 safety-gate service: 24-drug brand/generic normalization, oral `IR`/`SR`/`XL`/`ER`/`DR` formulation dose ceilings, fail-closed depot/LAI blocking, ASR canary, prompt-injection gate, and HMAC operator-approval tokens. |
| **[clinical-note-eval](https://github.com/ReforgePsychiatry/clinical-note-eval)** | `v0.1.0` | Single-encounter psychiatric extraction benchmark across 40 scratch-authored fictional psychiatric notes (10 PMHNP-authored + 30 synthetic expansion) with a formulation-aware dose guardrail. |
| **[prompt-eval-harness](https://github.com/ReforgePsychiatry/prompt-eval-harness)** | `v0.1.0` | Weighted deterministic rubric and critical-failure gate engine (`v1` regression suite + 30-case `frontier_v2` clinical/reasoning suite). |
| **[caption-canary](https://github.com/ReforgePsychiatry/caption-canary)** | `v0.1.0` | Deterministic medical ASR phonetic-drift detector scoring transcripts against topic-expected domain vocabulary. |
| **[intake-manifest](https://github.com/ReforgePsychiatry/intake-manifest)** | `v0.1.0` | Zero-dependency SHA-256 archive completeness verifier ensuring every file in an intake bundle is accounted for or failing closed. |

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
