# Foundation Modeling for Payment Intelligence

**A survey of Payment Transaction Foundation Models (PTFMs) through a Data–Model–Task perspective.**

[Taxonomy](#data-model-task-taxonomy) · [Representative Models](#representative-models) · [Research Directions](#challenges-and-future-directions) · [Citation](#citation)

**Yuehan Qin¹, Yingtong Dou², Chenxiao Yu¹, Jiate Li¹, Wei Yang¹, Zixiang Xu¹, Yue Zhao¹, Yuzhong Chen², Yiwei Cai²**

¹ University of Southern California, Los Angeles, CA  
² Visa Research, Foster City, CA

**Correspondence:** Yuzhong Chen ([yuzchen@visa.com](mailto:yuzchen@visa.com))

## Overview

Payment intelligence depends on heterogeneous transaction data: structured records, behavioral histories, entity relationships, and textual or semantic context. Payment Transaction Foundation Models (PTFMs) aim to learn reusable representations from large transaction corpora and adapt them to applications such as fraud detection, risk assessment, personalization, forecasting, and transaction understanding.

This survey connects **how transaction data are represented**, **how models learn from those representations**, and **which downstream tasks they support**. It examines architectures, pretraining objectives, adaptation strategies, and deployment trade-offs across academic research and industry developments, covering representative work published through **November 2026**.

The survey provides:

- **A data-centric taxonomy** of tabular, sequential, textual/semantic, and graph transaction data.
- **An architectural review** of transaction-native Transformers, LLM-based systems, graph models, and complementary modeling techniques.
- **A synthesis of the model landscape**, including the evolution of transaction foundation modeling from 2023 to 2026 and the boundaries of current generality.
- **A research agenda** for transferable, efficient, adaptive, and trustworthy payment intelligence.

![Evolution of transaction foundation modeling from 2023 to 2026, organized by modeling archetype and publication type.](assets/timeline.png)

*Figure 1 from the survey. The timeline distinguishes research papers from industry reports; full source mappings appear in Appendix Table 2.*

## Data-Model-Task Taxonomy

The same payment event can be represented as a table row, an element in a behavioral sequence, an edge in a transaction graph, or a semantic object linked to text and documents. Each representation exposes different signals and motivates different modeling choices.

| Data modality | Representative inputs | Key modeling considerations |
| --- | --- | --- |
| **Tabular / structured** | Transaction fields, account snapshots, behavioral aggregates, entity and risk features | Heterogeneous field types, sparse high-cardinality identifiers, contextual numerical values, feature interactions |
| **Sequential / temporal** | Customer purchases, account payment histories, merchant activity, wallet traces, cash-flow series | Irregular intervals, variable-length histories, long-range dependencies, temporal drift |
| **Textual / semantic** | Merchant descriptions, payment memos, receipts, invoices, external knowledge | Noisy or sparse text, semantic grounding, document layout, alignment with structured records |
| **Graph / relational** | Customer–merchant graphs, account-transfer networks, device and entity relations, knowledge graphs | Heterogeneous relations, evolving topology, multi-hop dependencies, graph construction choices |

![Data–Model–Task taxonomy connecting transaction modalities, model families, representative methods, and downstream tasks.](assets/taxonomy.png)

*Figure 3 from the survey. Connections are illustrative and many-to-many. Supporting architectures and task-specific baselines are included alongside foundation models.*

### Modeling approaches

- **Transaction-native Transformers:** field- and event-level encoding, hierarchical architectures, temporal representations, masked modeling, autoregressive prediction, and contrastive learning.
- **LLM-based transaction systems:** transaction serialization, structured-input adapters, representation alignment, retrieval augmentation, document understanding, and agentic workflows.
- **Graph-based models:** static, heterogeneous, multi-relational, dynamic, subgraph, and graph-Transformer formulations for transaction networks.
- **Complementary methods:** autoencoders, tree ensembles, diffusion models, recurrent networks, and related temporal models for representation learning, prediction, and synthesis.

<details>
<summary><strong>View transaction foundation model architectures</strong></summary>

![Transaction foundation model architectures, including event encoding, hierarchical Transformers, tokenized sequences, LLM alignment, sequence representation learning, and in-context tabular prediction.](assets/architectures.png)

*Figure 4 from the survey. Architectures differ in their input units, field encoding, sequence modeling, learning objectives, and integration with language models. Appendix Table 3 maps model abbreviations to publications.*

</details>

### Downstream tasks

| Task family | Examples |
| --- | --- |
| **Representation learning** | Transaction, user, and merchant embeddings; retrieval; clustering; downstream transfer |
| **Predictive modeling** | Fraud and risk scoring; anti-money laundering; next-event, merchant, amount, and time prediction; cash-flow forecasting |
| **Personalization** | Customer profiling, preference and intent modeling, merchant characterization, recommendation |
| **Generation and completion** | Synthetic transactions and histories, missing-value imputation, data augmentation, scenario simulation |
| **Explanation and reasoning** | Document-grounded analysis, transaction explanations, investigation, decision support |

## Representative Models

The following selection offers entry points into the survey. Groupings describe technical roles and may overlap; they are not performance rankings. For the broader model inventory and source details, see **Tables 1–4** in the paper.

| Modeling direction | Selected work | Focus |
| --- | --- | --- |
| Field- and time-aware modeling | [FATA-Trans](https://doi.org/10.1145/3583780.3614879), [PRAGMA](https://arxiv.org/abs/2604.08649) | Structured transaction fields, temporal context, and contextual representation learning |
| Transaction-native pretraining | [TransactionGPT](https://arxiv.org/abs/2511.08939), [TREASURE](https://arxiv.org/abs/2511.19693) | Transaction representations and autoregressive learning for reusable payment intelligence |
| Structured payment pretraining | [Large Payments Model (LPM)](https://arxiv.org/abs/2611.15814) | JPMorgan Chase's field-level masked reconstruction and temporal sequence modeling for reusable payment representations |
| Tokenization-based sequence modeling | [nuFormer](https://arxiv.org/abs/2507.23267), [PANTHER](https://arxiv.org/abs/2510.10102) | Converting transaction attributes into token sequences for behavioral modeling |
| Recurrent transaction representations | [TallierLTM](https://doi.org/10.1145/3604237.3626850) | Generative autoregression and purchasing representations from transaction histories |
| Sequence representation learning | [PDT](https://arxiv.org/abs/2306.01913), [MSDP](https://doi.org/10.1145/3583780.3614714) | Time-aware bipartite interactions and multi-scale behavioral distribution prediction |
| Transaction–language alignment | [LATTE](https://arxiv.org/abs/2508.10021), [SeqLLM](https://arxiv.org/abs/2608.03063) | Connecting behavioral representations with textual embeddings or LLM interfaces |
| Predictive question answering | [MINT](https://arxiv.org/abs/2608.14198) | Zero-shot prediction over transaction data |
| In-context structured prediction | [TabPFN-3](https://arxiv.org/abs/2605.13986), [KumoRFM-2](https://arxiv.org/abs/2604.12596) | Prediction conditioned on labeled examples from tables or relational databases |
| Retrieval and agentic systems | [SR-Fraud](https://arxiv.org/abs/2609.27287), [PersonaAgent](https://arxiv.org/abs/2611.08094) | Reflective fraud detection and refreshable behavioral memory for anomaly scoring |

**Generality requires careful interpretation.** Reuse across tasks within one institution, transfer across populations or time periods, adaptation to unfamiliar schemas, and prediction for unseen questions are distinct capabilities. Evidence for one does not establish all of them. General-purpose tabular or graph architectures are discussed for their relevance to payment modeling; inclusion does not establish deployment in payment systems.

## Challenges and Future Directions

The survey identifies eight connected research areas:

1. **Heterogeneous data and multimodal representation:** integrate field-level, temporal, relational, and semantic evidence while preserving their structure.
2. **Domain dependence and task heterogeneity:** improve transfer across institutions, schemas, populations, and prediction tasks.
3. **Scarce supervision and synthetic data:** learn from limited labels and validate the utility and fidelity of generated transactions.
4. **Non-stationarity, delayed feedback, and continual learning:** adapt to changing behavior and fraud patterns when outcomes arrive late.
5. **Online serving and deployment constraints:** balance model capacity with latency, throughput, memory, and maintenance costs.
6. **Privacy, security, and trustworthy decisioning:** develop robust, interpretable, auditable models for sensitive transaction environments.
7. **Auto-research and self-evolving systems:** explore automated model improvement with independent validation and controlled deployment.
8. **Agentic systems and agentic payment:** coordinate models, memory, and tools while aligning payment actions with user intent and authorization.

## Reading Guide

| Section | What to read it for |
| --- | --- |
| **§2 — Transaction Data** | Data representations and the characteristics that motivate model design |
| **§3.1 — Transformer** | Transaction-native and LLM-based architectures, pretraining, and adaptation |
| **§3.2 — Graph-based Transaction Models** | Entity relationships, transaction networks, and relational learning |
| **§3.3 — Other Modeling Techniques** | Autoencoders, trees, diffusion models, and recurrent networks |
| **§3.4 — Current Landscape** | Architectural trade-offs, industrial systems, and boundaries of generality |
| **§4 — Challenges and Future Directions** | Open problems and a research agenda |
| **§6 — Additional Details** | Publication mappings for the timeline and architecture figures |

## Repository Contents

This repository contains an overview of the survey, selected references, and figures. The manuscript PDF is not currently hosted here. Training code, model checkpoints, and transaction datasets are not included.

```text
.
├── README.md
├── citation.bib
└── assets/
    ├── timeline.png
    ├── taxonomy.png
    └── architectures.png
```

## Citation

If you find this survey useful, please cite the manuscript. A BibTeX entry is also available in [citation.bib](citation.bib).

```bibtex
@misc{qin2026foundationpayment,
  title  = {Foundation Modeling for Payment Intelligence},
  author = {Qin, Yuehan and Dou, Yingtong and Yu, Chenxiao and Li, Jiate
            and Yang, Wei and Xu, Zixiang and Zhao, Yue and Chen, Yuzhong
            and Cai, Yiwei},
  year   = {2026},
  note   = {Survey manuscript},
  url    = {https://github.com/Visa-Payment-Foundation-Modeling/visa-payment-fm}
}
```

## Scope and Attribution

This survey organizes technical research through a Data–Model–Task framework. References to organizations and their work provide scholarly attribution and technical context; they do not imply endorsement or commercial ranking. Reported results should be interpreted within their original sources and evaluation settings, rather than as independent validation or like-for-like comparisons.
