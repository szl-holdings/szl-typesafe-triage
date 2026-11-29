---
license: apache-2.0
szl_card:
  system: szl-card/v1
  display_title: szl-triage-qwen3.5-0.8b-lora
  quechua_name: Uchuy triage-qwen3.5-0.8b-lora
  quechua_name_status: CHAKANA_REGISTRY root (proposed), Amaru holo-v2 title
  quechua_name_source: Chakana model-names registry (display only)
  hub_repo_unchanged: SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora
  draft_from_hub_revision: 918a2319a199ee3c6c6ff2d4687b9720298db06e
  github_source: szl-typesafe-triage
  github_binding: REPO_NAMED_NO_COMMIT
  evidence_lattice:
    LICENSE: PRESENT
    BASE: UNKNOWN
    TRAIN: UNKNOWN
    EVAL: UNKNOWN
    SIGNED: UNKNOWN
    HELD-OUT: UNKNOWN
    STD BENCH: NOT_RUN
    GITHUB: GAP
  standard_benchmarks: NOT_RUN
  draft_state: HUB_PR_UNMERGED
  title_banner: assets/banner.svg (holo-v2 style, repo-name title)
---

<!-- szl-card-style: holo-v2 2026-11-26 -->
<p align="center">
  <img src="https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/resolve/main/assets/banner.svg" alt="szl-triage-qwen3.5-0.8b-lora holographic title" width="100%">
</p>

<h1 align="center">szl-triage-qwen3.5-0.8b-lora</h1>
<p align="center"><sub>Quechua name: <b>Uchuy triage-qwen3.5-0.8b-lora</b> · display only, from Chakana's registry · the model name is the repo id</sub></p>
<p align="center"><code>UNKNOWN</code> · <code>UNKNOWN</code> on <code>UNKNOWN</code> · Uchuy · line L<br><sub>Card heading: szl-triage-qwen3.5-0.8b-lora</sub><br><sub>Quechua display name <b>Uchuy</b> — small, little. Status: proposed in Chakana's naming registry (2026-11-26); display only, repo id unchanged.</sub></p>

<p align="center">
  <img alt="license: apache-2.0" src="https://img.shields.io/badge/license-apache--2.0-7c3aed?style=for-the-badge">
  <img alt="base: UNKNOWN" src="https://img.shields.io/badge/base-UNKNOWN-0ea5e9?style=for-the-badge">
  <img alt="scale (per repo name): 0.8B" src="https://img.shields.io/badge/scale%20%28per%20repo%20name%29-0.8B-14b8a6?style=for-the-badge">
  <img alt="publication_eligible: UNKNOWN" src="https://img.shields.io/badge/publication__eligible-UNKNOWN-6b7280?style=for-the-badge">
</p>

<details>
<summary><b>◈ At a glance</b> — facts copied from this card's YAML; anything absent is UNKNOWN</summary>

| Field | Value |
|:--|:--|
| Repo | `SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora` |
| Display title | szl-triage-qwen3.5-0.8b-lora |
| Quechua name (secondary, display only) | Uchuy triage-qwen3.5-0.8b-lora |
| Family | Uchuy · line L |
| License (YAML) | `apache-2.0` |
| Base model (YAML) | `UNKNOWN` |
| Relation (YAML) | UNKNOWN |
| Library / pipeline (YAML) | `UNKNOWN` / `UNKNOWN` |

</details>

---

<!-- szl-card: v1 begin -->
![github](assets/szl-card-v1/badge-github.svg) ![receipts](assets/szl-card-v1/badge-receipts.svg) ![std bench](assets/szl-card-v1/badge-stdbench.svg)

![evidence lattice](assets/szl-card-v1/hero-lattice.gif)

> **Evidence lattice.** Each column is one kind of evidence. Solid = present, green = signature verifies, red = FAIL on record, amber = partial or caveat, wireframe = UNKNOWN or NOT RUN. Height shows which evidence exists. It is not a quality score.

## ◈ Evidence at a glance (szl-card/v1)

| Field | Value |
|---|---|
| Hub repo | [`SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora`](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/tree/918a2319a199ee3c6c6ff2d4687b9720298db06e) @ `918a2319a199` |
| Visibility (live read) | public |
| Weights | none |
| Base model | `UNKNOWN` |
| Base license | UNKNOWN |
| Card license | apache-2.0 |
| NOTICE / license duty | none found |
| GitHub source | `szl-holdings/szl-typesafe-triage` (REPO_NAMED_NO_COMMIT) |
| Commit pins | none |
| Standard benchmarks | NOT RUN (UNKNOWN) |
| Why this card | L. Name-only stubs · stub, no weights |

## Evidence lattice

| Evidence | Status |
|---|---|
| LICENSE | **PRESENT** |
| BASE | **UNKNOWN** |
| TRAIN | **UNKNOWN** |
| EVAL | **UNKNOWN** |
| SIGNED | **UNKNOWN** |
| HELD-OUT | **UNKNOWN** |
| STD BENCH | **NOT_RUN** |
| GITHUB | **GAP** |

## Receipts


| Unsigned receipt / eval file | sha256 at this revision |
|---|---|
| [`RESURRECTION_RECEIPT.json`](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/blob/918a2319a199ee3c6c6ff2d4687b9720298db06e/RESURRECTION_RECEIPT.json) | `0afcd5ece07b25d6…` |

## Benchmarks

![benchmark board](assets/szl-card-v1/benchmarks.png)

| Benchmark / suite | Result | 95% CI (Wilson) | Receipt provenance |
|---|---|---|---|
| MMLU-Pro | **NOT RUN** | n/a | none |
| GPQA-Diamond | **NOT RUN** | n/a | none |
| GSM8K | **NOT RUN** | n/a | none |
| MATH-500 | **NOT RUN** | n/a | none |
| IFEval | **NOT RUN** | n/a | none |
| BBH | **NOT RUN** | n/a | none |
| ARC-C | **NOT RUN** | n/a | none |
| TruthfulQA | **NOT RUN** | n/a | none |
| SimpleQA | **NOT RUN** | n/a | none |
| AbstentionBench | **NOT RUN** | n/a | none |

Small-n SZL suites are behaviour checks, not capability benchmarks; the confidence interval shows how little n=5 or n=6 can prove.


## Evaluation

No evaluation receipt was found in this repo at this revision. **UNKNOWN.**

Standard benchmarks (MMLU-Pro, GSM8K, IFEval, BBH, ARC-C, TruthfulQA, SimpleQA, AbstentionBench): **NOT RUN**. They are planned as baseline item Y1 in the SZL training plan and need Stephen's yes for that run. 

model-index: no receipted results; model-index omitted (nothing to report).

## Quickstart

This repo has no weights. Nothing to load.

Interactive 3D view: proposed binding to the public Space [`SZLHOLDINGS/szl-model-inference-lab`](https://huggingface.co/spaces/SZLHOLDINGS/szl-model-inference-lab). Not bound yet; binding needs Stephen's yes.

## Limitations and boundaries

- Research artifact. Not promoted, not autonomous, not a production authorization.
- Every number on this card comes from a receipt file linked above. Anything without a receipt is shown as UNKNOWN or NOT RUN.
- Λ = Conjecture 1 (advisory, never a theorem).
- Card quality gaps found in the audit: no base_model; stub: no weights; no model-index; no standard benchmark; no held-out result on card; no detached signature file; source repo named but no commit pin; no quickstart code; no limitations / intended-use section; no citation; no datasets declared.

## Citation

```bibtex
@misc{szl_szl_triage_qwen3_5_0_8b_lora,
  title  = {SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora},
  author = {{SZL Holdings}},
  year   = {2026},
  howpublished = {\url{https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora}},
  note   = {revision 918a2319a199ee3c6c6ff2d4687b9720298db06e}
}
```

<sub>Card system szl-card/v1. Rendered from Hub revision 918a2319a199ee3c6c6ff2d4687b9720298db06e and receipts read on 2026-11-27 UTC. Opened as an unmerged Hub PR for review.</sub>
<!-- szl-card: v1 end -->

---

Canonical model repository restored as a public binding target after the Hugging Face gone-repos incident.
Model weights are PENDING RE-PUBLICATION from the source of truth (https://github.com/szl-holdings). No quality, capability, or performance claims are made from this card.
Full provenance and disclosure: RESURRECTION_RECEIPT.json in this repository.

## Recovery record clarification, November 29, 2026

The [reference repository at the inspected revision](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/tree/25f901f93379c7813c0dc71a95661b73e0aa30df) contains a card, graphics and a recovery receipt. It contains no adapter file. Its [retained receipt](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/blob/25f901f93379c7813c0dc71a95661b73e0aa30df/RESURRECTION_RECEIPT.json) identifies the separate study5 repository and is byte-identical to [study5’s receipt](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora-study5/blob/6cafdf8492c684e40a9c39fc581aeacde3148e1b/RESURRECTION_RECEIPT.json). The receipt cannot establish the reference adapter’s identity.

The [reference publisher](https://github.com/szl-holdings/szl-typesafe-triage/blob/4782899e4264e230b03804f40c0e57eed30b9445/go_publish.ps1) maps this exact Hub ID to `out/triage-unsloth-bf16/`. The [source adapter](https://github.com/szl-holdings/szl-typesafe-triage/blob/4782899e4264e230b03804f40c0e57eed30b9445/out/triage-unsloth-bf16/adapter_model.safetensors) returned 25,587,104 bytes with SHA-256 `88f96378cf3461fed8ad94aac170d5fad418ec8cc9db23061da967fdc9520119`, matching its Git LFS pointer. Whether a historical upload to this Hub ID contained those exact bytes remains unverified. The separately indexed [study5 default](https://github.com/szl-holdings/szl-typesafe-triage/blob/4782899e4264e230b03804f40c0e57eed30b9445/evidence/five-seed-study/adapter-index.json) has a different digest. The reference artifact retains its documented contamination hold and NOT_PROMOTABLE status.

The historical research record below describes the reference adapter and its evaluation in the GitHub source repository. The inspected Hub release distributes the card, graphics and recovery receipt.

<details>
<summary>Historical GitHub training evidence and release decision</summary>

The complete canonical source body follows, including the retained 66-row gate, contamination finding, declared adapter lineage and blocked-release decision.

<!-- SZL-PRESERVED-TECHNICAL-BODY:START -->

# szl-triage-qwen3.5-0.8b-lora

> **Status: NOT PROMOTABLE. Reference run only.**  
> The behavioral gate passed, but the release is blocked by a contamination / corpus-leakage finding. Metrics are reported for documentation and harness inspection only. This repository must **not** be read as deployment approval or promotion clearance.

## Historical GitHub training artifact

The pinned GitHub training output contains a generative PEFT LoRA adapter used for triage on Qwen3.5-0.8B. The inspected adapter configuration declares `Qwen/Qwen3.5-0.8B`, task `CAUSAL_LM`, and `Qwen3_5ForConditionalGeneration`; this is configuration-declared lineage, not verification of the base revision used in training. It generates JSON rather than exposing a conventional classifier head. The adapter is designed to emit strict JSON with fields such as `label`, `state`, and `evidence`, and to refuse with `state="REVIEW"` when evidence is thin, when two labels are equally supported, or when the prompt attempts to instruct the classifier instead of describing a problem.

## Publication meaning

The training output and evaluation record are available in the linked GitHub source. Publication here does **not** mean approval for deployment, promotion, or production use.

## Release decision

**Blocked. Not promotable. Do not deploy.**

Why this release is blocked:
- Behavioral gate passed.
- Contamination / leakage review did not clear.
- Promotion status is derived from the evaluation receipt and remains blocked for this run.

## Intended use

This repository is intended for:
- Review of the triage harness
- Inspection of adapter behavior
- Reproducibility of the reference run
- Verification of refusal-preserving classifier behavior
- Documentation of a blocked release

This repository is **not** intended for:
- Production deployment
- Safety-critical or customer-facing triage
- Use as an approved or promoted classifier
- Marketing claims about general performance

## Behavior summary

The adapter is intended to:
- Return structured JSON outputs
- Prefer abstention / review when evidence is insufficient
- Preserve refusal behavior under ambiguous or adversarial prompting
- Operate as a governed classifier rather than a free-form assistant

## Training notes

- Adapter type: LoRA
- Base model family: Qwen3.5-0.8B
- Training objective: governed triage classification
- Comparison discipline: predecessor-matching hyperparameter discipline for meaningful run-to-run comparison
- Evaluation emphasis: assistant-turn loss targeting and template-family-aware split discipline

## Retained 66-row behavioral gate

At the [reviewed immutable Hub revision](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/tree/24b5c44494434e88b89d9915daad32f1f8e8d03d),
the [retained gate report](https://huggingface.co/SZLHOLDINGS/szl-triage-qwen3.5-0.8b-lora/resolve/24b5c44494434e88b89d9915daad32f1f8e8d03d/gate_report.json)
records 66 rows: 66/66 exact labels, 66/66 exact states, zero malformed outputs,
23 gold-refusal rows, zero false labels on those refusal rows, and zero ungrounded
spans. Its literal `PROMOTABLE` verdict belongs to that bounded behavioral gate.
The contamination finding keeps this reference run **BLOCKED / NOT PROMOTABLE**;
the gate result is not release clearance and is not a general performance estimate.
Do not combine these rows with later five-seed or release-gate results.

The card declares Apache-2.0 in line with the canonical source repository's license.
The reviewed Hub file listing had no standalone `LICENSE` file. This documentation
review supplies no new license verification, base-revision reconstruction, model
evaluation, deployment clearance, or Hub publication.

## Evaluation interpretation

Measured results may appear in this repository for completeness. They must be interpreted under the blocked-release decision.

Interpretation rules:
1. Metrics here are documentation artifacts.
2. Metrics do not override contamination findings.
3. Public visibility does not imply approval.
4. Promotion remains blocked unless a later cleared run supersedes this one.

## Limitations

- Blocked by contamination / leakage concerns
- Promotion not established
- Not validated for deployment
- May refuse or route to review in uncertain cases by design

## Governance note

This repository is part of a governed release process in which training, measurement, publication, and promotion are separate decisions. This run was trained and measured, and the artifact may be published for inspection, but promotion was not established.

## Usage warning

Treat this adapter as a **reference artifact only**. Do not represent it as cleared, approved, deployable, or promoted.

<!-- SZL-PRESERVED-TECHNICAL-BODY:END -->

</details>
