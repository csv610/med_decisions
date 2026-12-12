# MedDecisions

**A tri-state benchmark for evaluating clinical question verification models.**

MedDecisions contains 4,100 synthetic medical questions across 41 specialties. Each question is labeled `true`, `false`, or `uncertain`. The repository includes the dataset source, validation and evaluation scripts, archived model outputs, and analysis figures.

> **Research use only.** This benchmark is not a clinical reference and is not validated for diagnosis, treatment selection, or patient-facing medical advice. Do not use its labels or model outputs to make decisions about patient care.

For the full technical analysis, see [tech_article.md](tech_article.md).

## Dataset at a glance

- **4,100** questions across **41** medical specialties
- **100** questions per specialty
- Per specialty: **40 `true`**, **40 `false`**, and **20 `uncertain`** labels
- Each full record contains a question, answer, specialty, and explanation
- Synthetic, offline content; no protected health information (PHI)

The benchmark is intentionally balanced by label within each specialty. Its measured performance should not be assumed to represent real-world clinical prevalence or performance.

## Evaluation snapshot

The following results are reported from the checked-in `evaluation_results.json` run: `pplx-decider-flash` queried through `ollama.systemone` on all 4,100 records in `med_decisions.json`.

| Metric | Result |
| --- | ---: |
| Accuracy | 92.20% (3,780 / 4,100) |
| Macro F1 | 90.44% |
| Multiclass Brier score | 0.1300 |
| Expected calibration error | 0.0766 |
| Mean query latency | 1.048 s |

At a top-class confidence threshold of 0.90, the recorded run covers 50.24% of questions at 99.56% accuracy. At 0.95, it covers 30.05% at 99.84% accuracy. These are measurements on this benchmark, not evidence of clinical safety.

The repository also contains `eval_medgemma.json` (3,229 / 4,100 correct; 78.76%) and `evaluation_llm_results.json` (825 / 4,100; 20.12%). Those archived files do not record the model name or run configuration, so their provenance cannot be independently confirmed from the artifacts. The current `eval_llm.py` default is `medgemma`; that does not establish which model produced either archived result.

The `pplx-decider-flash` run made 320 errors, including 47 `false` questions predicted as `true` and 186 `uncertain` questions missed. Review the detailed results and the limitations in [tech_article.md](tech_article.md) before interpreting these metrics.

## Repository contents

| Path | Description |
| --- | --- |
| `data_catalog/` | Specialty modules containing the source questions and explanations |
| `build_dataset.py` | Compiles and validates the source modules |
| `med_decisions.json` | Full dataset with specialty and explanation fields |
| `med_decisions_minimal.json` | Compact dataset with question and answer fields |
| `eval_decisions.py` | Evaluates with the Ollama System One decision interface |
| `eval_llm.py` | Evaluates an Ollama chat model |
| `evaluation_results.json` | Detailed results from the `pplx-decider-flash` run |
| `eval_medgemma.json`, `evaluation_llm_results.json` | Archived LLM evaluation outputs; run metadata is unavailable |
| `plot_results.py` | Generates the specialty accuracy chart from `evaluation_results.json` |
| `accuracy_by_specialty.png`, `figures/` | Evaluation visualizations |
| `tech_article.md` | Full technical analysis of the benchmark and results |

## Setup

Use Python 3. Install the project dependencies in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Evaluation scripts also require a running [Ollama](https://ollama.com/) service and the model or interface used for the selected evaluation. The decision evaluation expects `pplx-decider-flash` to be available through `ollama.systemone`. The chat evaluation requires the selected model to be available to Ollama.

## Usage

### Rebuild and validate the dataset

```bash
python build_dataset.py
```

This validates the 41 source modules, checks question uniqueness and answer labels, and writes both dataset JSON files in the repository root.

### Run the decision-model evaluation

```bash
python eval_decisions.py
```

This evaluates every record in `med_decisions.json` sequentially and writes per-question predictions, probabilities, timing, and summary metrics to `evaluation_results.json`. It replaces the existing output file.

### Run an Ollama chat-model evaluation

```bash
python eval_llm.py --model medgemma
```

The model option is configurable (also `-m`) and defaults to `medgemma`. This runs all 4,100 questions and replaces `evaluation_llm_results.json` with the new run. The output does not store the selected model name; record the model and run configuration separately when retaining results.

### Regenerate the specialty chart

```bash
python plot_results.py
```

This reads `evaluation_results.json` and writes `accuracy_by_specialty.png`. The publication figures in `figures/` are checked-in artifacts and are not generated by this script.

## Data format

Each item in `med_decisions.json` has this shape:

```json
{
  "question": "Example clinical question?",
  "answer": "uncertain",
  "specialty": "Cardiology",
  "explanation": "The answer depends on the clinical context."
}
```

Allowed answer values are `true`, `false`, and `uncertain`. The minimal dataset retains only `question` and `answer`.

## Figures

- [Reliability diagram](figures/fig1_reliability_diagram.png) — calibration by confidence bin
- [Risk-coverage plot](figures/fig2_risk_coverage.png) — selective accuracy and false-to-true errors across confidence thresholds
- [Specialty accuracy with confidence intervals](figures/fig3_specialty_accuracy.png) — per-specialty results with 95% Wilson intervals
- [Specialty accuracy chart](accuracy_by_specialty.png) — generated by `plot_results.py`

## Limitations and responsible use

MedDecisions is a synthetic benchmark with a fixed, balanced label distribution. Scores depend on the dataset, model, prompt, interface, and run configuration; they should not be interpreted as clinical validation or generalized to patient populations. In particular, a high-confidence prediction can still be wrong. The benchmark and included models are for research and evaluation only, not autonomous clinical decision-making.
