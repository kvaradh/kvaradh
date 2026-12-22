# Hi, I'm Kavin

I'm an MS student in AI and Computational Drug Discovery at UCSF. I build machine learning and LLM-agent tools for drug discovery, and I care most about knowing when a model's answer can be trusted.

## Projects

- **[CS230: Similarity schedules for RL lead optimization](https://github.com/kvaradh/cs230-similarity-schedules)**: post-trained an 87M-parameter molecule generator with GRPO + LoRA across 800 controlled runs, testing whether a tightening similarity constraint beats a fixed one. It cut wasted training updates 8.6× compared with a tight fixed constraint, though it didn't beat a fixed constraint on the main endpoint. Stanford CS230, Fall 2026.
- **[CellGemma drug repurposing screen](https://github.com/kvaradh/cellgemma-luad-repurposing)**: screened 2,201 approved drugs for KRAS-mutant lung cancer with Google's CellGemma on a GPU cluster, benchmarked it against real experiments (0.887 agreement against 0.835 for a drug-blind baseline), and built a LangGraph agent that checks each candidate against the literature.

## Research

- **Zhao Lab, UCSF School of Pharmacy:** leading a project that feeds machine-learned predictions into mechanistic pharmacology models, toward an agentic pipeline for early drug development decisions.
- **Chun Lab, UCSF School of Pharmacy:** computational lead on a lupus cohort study, running a self-hosted LLM over clinical notes to extract kidney biopsy measures.

## Background

MS in Data Science and Marketing Analytics, Erasmus School of Economics. Stanford CS230 (Deep Learning) through the UCSF exchange.

**Tools:** Python, PyTorch, Hugging Face (TRL, PEFT), LangGraph, RDKit, Chemprop, Boltz-2, Slurm GPU clusters, AWS.

[LinkedIn](https://www.linkedin.com/in/kavinvaradh)
