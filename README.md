# Rosetta

Mechanistic interpretability research on how transformer models encode concepts.

*Named for the Rosetta Stone — the same inscription in multiple scripts. These papers ask whether transformer models of different architectures encode concepts in the same geometric language.*

Three published preprints, a fourth line under revision, and three public repos.

---

## Repositories

| Repo | Purpose |
|---|---|
| [rosetta_tools](https://github.com/jamesrahenry/Rosetta_Tools) | Python library — activation extraction, CAZ metrics, Procrustes alignment, ablation, GEM construction. Install: `pip install rosetta_tools` (PyPI) or `pip install "rosetta_tools[extract,quantize]"` for GPU work |
| [rosetta_analysis](https://github.com/jamesrahenry/Rosetta_Analysis) | Analysis scripts — figures and tables for the papers; reproduce scripts in `scripts/` |
| [Rosetta_Concept_Pairs](https://github.com/jamesrahenry/Rosetta_Concept_Pairs) | Dataset — 18 concepts, 42,616 contrastive records, Apache 2.0; read its `KNOWN_DEFICIENCIES.md` |

---

## Papers

| | Title | Where | Summary |
|---|---|---|---|
| 1 | The Concept Allocation Zone: Tracking How Concepts Form Across Transformer Depth | [arXiv:2605.24856](https://arxiv.org/abs/2605.24856) (v2) | A framework and detector for where concepts become separable across depth. Separation curves are frequently multimodal. None of the seven pre-registered predictions is confirmed. |
| 2 | Geometric Evolution Maps: Extracting Stable Concept Probes from Transformer Residual Streams | [arXiv:2605.25848](https://arxiv.org/abs/2605.25848) (v2) | The probe direction rotates during assembly. Probing after it settles is more precise, an advantage a depth-matched control attributes to later layers rather than the handoff boundary itself. |
| 3 | Concept Encoding Strategies Across 28 Transformers: A Concept Allocation Zone and Geometric Evolution Map Evaluation | [Zenodo 10.5281/zenodo.22016917](https://doi.org/10.5281/zenodo.22016917) | The detected structures are geometrically causal under ablation and patching. None of the seven pre-registered predictions is confirmed outright. |
| 4 | Cross-architecture convergence (Platonic Representation Hypothesis) | Not published; under revision | Earlier convergence claims from this line should not be cited. It is being rebuilt on new data with stricter controls. |

Version 2 of Paper 1 withdraws several version 1 claims; see its "Changes from Version 1" section.

---

## Notebooks

Five Jupyter notebooks in [`notebooks/`](notebooks/) provide hands-on introductions — no prior familiarity with the papers required.

| Notebook | What it does | Requirements |
|----------|--------------|--------------|
| [`01_caz_framework_introduction.ipynb`](notebooks/01_caz_framework_introduction.ipynb) | Tour of the main findings across architectures using pre-computed results from Hugging Face | CPU, no model |
| [`02_gem_paper_companion.ipynb`](notebooks/02_gem_paper_companion.ipynb) | Companion walkthrough for Paper 2 (GEM) on pre-computed results | CPU, no model |
| [`03_caz_validation_paper_companion.ipynb`](notebooks/03_caz_validation_paper_companion.ipynb) | Companion walkthrough for Paper 3 (CAZ Validation) on pre-computed results | CPU, no model |
| [`04_caz_implementation_demo.ipynb`](notebooks/04_caz_implementation_demo.ipynb) | Implement the metrics and Procrustes alignment from scratch; reproduce the Paper 4 cross-architecture convergence result | CPU, no model |
| [`05_caz_interactive_demo.ipynb`](notebooks/05_caz_interactive_demo.ipynb) | Load Qwen2.5-7B (4-bit) and run CAZ on your own concept pairs | GPU ≥ 6 GB |

Pre-computed results are in the [Rosetta Activations](https://huggingface.co/datasets/james-ra-henry/Rosetta-Activations) dataset on Hugging Face.

---

## Reproducing results

Reproduce scripts are in `scripts/` in [rosetta_analysis](https://github.com/jamesrahenry/Rosetta_Analysis).

```bash
git clone https://github.com/jamesrahenry/Rosetta_Analysis.git
git clone https://github.com/jamesrahenry/Rosetta_Concept_Pairs.git
cd Rosetta_Analysis
```

The reproduce scripts use `uv sync` to install all dependencies automatically (including rosetta_tools). Install [uv](https://docs.astral.sh/uv/) if not already present.

| Paper | Reproduce script |
|-------|-----------------|
| 1 — CAZ Framework | `bash scripts/reproduce_p1.sh` |
| 2 — GEM | `bash scripts/reproduce_p2.sh` |
| 3 — CAZ Validation | `bash scripts/reproduce_p3.sh` |
| 4 — historical, unpublished | `bash scripts/reproduce_p4.sh` |

All scripts read from `~/rosetta_data/` and write figures to `~/rosetta_data/results/`. Pre-extracted activations can be restored from Hugging Face — see `rosetta_analysis/README.md`.

## Citation & archival DOIs

| Artifact | Archival DOI |
|---|---|
| rosetta_tools v1.3.1 (library, as cited by the papers) | [10.5281/zenodo.20361433](https://doi.org/10.5281/zenodo.20361433) |
| Rosetta_Concept_Pairs (corpus) | [10.5281/zenodo.20059650](https://doi.org/10.5281/zenodo.20059650) |
| Rosetta_Analysis v1.1.0 (analysis code) | [10.5281/zenodo.21583139](https://doi.org/10.5281/zenodo.21583139) |
| Rosetta-Activations (HF dataset) | [10.57967/hf/9725](https://doi.org/10.57967/hf/9725) |

---

James Henry · [jamesrahenry@henrynet.ca](mailto:jamesrahenry@henrynet.ca) · [ORCID 0009-0005-7126-9466](https://orcid.org/0009-0005-7126-9466)
