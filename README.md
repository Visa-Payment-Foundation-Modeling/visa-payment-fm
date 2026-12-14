# Foundation Modeling for Payment Intelligence

[Paper](https://arxiv.org/abs/2612.06555) · [PDF](https://arxiv.org/pdf/2612.06555) · [Figure gallery and downloads](FIGURES.md)

**A survey of Payment Transaction Foundation Models (PTFMs) through a Data–Model–Task perspective.**

[Taxonomy](#data-model-task-taxonomy) · [Graph Archetypes](#graph-model-archetypes) · [Representative Models](#representative-models) · [Research Directions](#challenges-and-future-directions) · [Citation](#citation)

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

![Evolution of transaction foundation modeling from 2023 to 2026, organized by modeling archetype and publication type.](https://raw.githubusercontent.com/Visa-Payment-Foundation-Modeling/visa-payment-fm/b6bd5c2ed81f87d15fc79af9647c7040887c0456/assets/timeline.png)

[Download figure PDF](assets/timeline.pdf) · [All figures](FIGURES.md)

*Figure 1 from the survey. The timeline distinguishes research papers from industry reports; full source mappings appear in Appendix Table 2.*

## Data-Model-Task Taxonomy

The same payment event can be represented as a table row, an element in a behavioral sequence, an edge in a transaction graph, or a semantic object linked to text and documents. Each representation exposes different signals and motivates different modeling choices.

| Data modality | Representative inputs | Key modeling considerations |
| --- | --- | --- |
| **Tabular / structured** | Transaction fields, account snapshots, behavioral aggregates, entity and risk features | Heterogeneous field types, sparse high-cardinality identifiers, contextual numerical values, feature interactions |
| **Sequential / temporal** | Customer purchases, account payment histories, merchant activity, wallet traces, cash-flow series | Irregular intervals, variable-length histories, long-range dependencies, temporal drift |
| **Textual / semantic** | Merchant descriptions, payment memos, receipts, invoices, external knowledge | Noisy or sparse text, semantic grounding, document layout, alignment with structured records |
| **Graph / relational** | Customer–merchant graphs, account-transfer networks, device and entity relations, knowledge graphs | Heterogeneous relations, evolving topology, multi-hop dependencies, graph construction choices |

![Data–Model–Task taxonomy connecting transaction modalities, model families, representative methods, and downstream tasks.](https://raw.githubusercontent.com/Visa-Payment-Foundation-Modeling/visa-payment-fm/b6bd5c2ed81f87d15fc79af9647c7040887c0456/assets/taxonomy.png)

[Download figure PDF](assets/taxonomy.pdf) · [All figures](FIGURES.md)

*Figure 3 from the survey. Connections are illustrative and many-to-many. Supporting architectures and task-specific baselines are included alongside foundation models.*

### Modeling approaches

- **Transaction-native Transformers:** field- and event-level encoding, hierarchical architectures, temporal representations, masked modeling, autoregressive prediction, and contrastive learning.
- **LLM-based transaction systems:** transaction serialization, structured-input adapters, representation alignment, retrieval augmentation, document understanding, and agentic workflows.
- **Graph-based models:** static, heterogeneous, multi-relational, dynamic, subgraph, and graph-Transformer formulations for transaction networks.
- **Complementary methods:** autoencoders, tree ensembles, diffusion models, recurrent networks, and related temporal models for representation learning, prediction, and synthesis.

<details open>
<summary><strong>Figure 4 · Transaction Foundation Model Archetypes</strong></summary>

![Transaction foundation model architectures, including event encoding, hierarchical Transformers, tokenized sequences, LLM alignment, sequence representation learning, and in-context tabular prediction.](https://raw.githubusercontent.com/Visa-Payment-Foundation-Modeling/visa-payment-fm/b6bd5c2ed81f87d15fc79af9647c7040887c0456/assets/architectures.png)

[Download figure PDF](assets/architectures.pdf) · [All figures](FIGURES.md)

*Figure 4 from the survey. Architectures differ in their input units, field encoding, sequence modeling, learning objectives, and integration with language models. Appendix Table 3 maps model abbreviations to publications.*

</details>

<a id="graph-model-archetypes"></a>
<details open>
<summary><strong>Figure 5 · Graph Modeling Archetypes for Payment Transactions</strong></summary>

[![Graph model archetypes: homogeneous transfer graphs, heterogeneous transaction graphs, multi-relational graphs, dynamic graphs, group and sub-network structures, and graph Transformer / text–graph integration.](https://raw.githubusercontent.com/Visa-Payment-Foundation-Modeling/visa-payment-fm/b6bd5c2ed81f87d15fc79af9647c7040887c0456/assets/graph-archetypes.png)](assets/graph-archetypes.pdf)

[Download figure PDF](assets/graph-archetypes.pdf) · [Download PNG](assets/graph-archetypes.png) · [All figures](FIGURES.md)

*Six graph modeling archetypes for payment intelligence, illustrating how transaction networks capture entity relationships, temporal changes, and group-level patterns. See §3.2 of the survey for details.*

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

The following selection follows the architectural archetypes in **Figure 4**, with an additional row for retrieval and agentic systems discussed in the text. Models may appear in more than one category; the groupings are not performance rankings. For the broader model inventory and source details, see **Tables 1–4** in the paper.

| Modeling archetype | Selected work | Focus |
| --- | --- | --- |
| A1 · Event-encoded Sequence Modeling | [TREASURE](https://arxiv.org/abs/2511.19693), [TallierLTM](https://doi.org/10.1145/3604237.3626850) | Encoding each transaction as an event embedding, followed by Transformer or recurrent sequence modeling |
| A2 · Hierarchical Transformer Model | [FATA-Trans](https://doi.org/10.1145/3583780.3614879), [PRAGMA](https://arxiv.org/abs/2604.08649), [TransactionGPT (2D/3D)](https://arxiv.org/abs/2511.08939), [Large Payments Model (LPM)](https://arxiv.org/abs/2611.15814) | Field-level attention within transactions and temporal modeling across transaction histories |
| B · Tokenization-based Sequence Modeling | [nuFormer](https://arxiv.org/abs/2507.23267), [PANTHER](https://arxiv.org/abs/2510.10102) | Converting transaction attributes into discrete token sequences for causal behavioral modeling |
| C · LLM-aligned Modeling | [LATTE](https://arxiv.org/abs/2508.10021), [SeqLLM](https://arxiv.org/abs/2608.03063), [MINT](https://arxiv.org/abs/2608.14198) | Aligning transaction or behavioral representations with textual embeddings or LLM interfaces |
| D · Sequence Representation Learning | [PDT](https://arxiv.org/abs/2306.01913), [MSDP](https://doi.org/10.1145/3583780.3614714), [LATTE](https://arxiv.org/abs/2508.10021) | Learning entity or behavioral embeddings through paired-view alignment, contrastive learning, or future behavior-distribution prediction |
| E · In-context Tabular Modeling | [TabPFN-3](https://arxiv.org/abs/2605.13986), [KumoRFM-2](https://arxiv.org/abs/2604.12596) | Prediction conditioned on labeled context from tables or relational databases, without parameter updates in the in-context inference procedure |
| Retrieval and agentic systems | [SR-Fraud](https://arxiv.org/abs/2609.27287), [PersonaAgent](https://arxiv.org/abs/2611.08094) | Reflective fraud detection and refreshable behavioral memory for anomaly scoring |

*Variant and overlap notes: TransactionGPT is listed under A2 for its 2D/3D variants; its 1D variant uses event-level encoding. LPM includes both an Independent variant for individual records and a Sequence variant with temporal modeling. LATTE appears under both C and D, as in Figure 4.*

<details>
<summary><strong>Technical details: training objectives, tokenization, and merchant embeddings (§3.4.2)</strong></summary>

The following tables summarize the mechanisms described in **§3.4.2** of the survey. Training stages and model variants are distinguished where they use different signals.

### Training objectives and downstream adaptation

| Model | Prediction / reconstruction targets | Training objective | Downstream adaptation and reuse |
| --- | --- | --- | --- |
| [TransactionGPT](https://arxiv.org/abs/2511.08939) | Next-transaction time gap, amount, merchant identity, and merchant category code (MCC) | Squared error on log-transformed numerical targets and cross-entropy on categorical targets; supports joint downstream supervised losses and virtual-token projection regularization | Transaction generation, anomaly detection, and merchant-category prediction |
| [TREASURE](https://arxiv.org/abs/2511.19693) | Next-transaction attributes and current-transaction network signals, including response codes and system flags; these outcome signals are targets rather than inputs | Gaussian negative log-likelihood (NLL) for log-transformed numerical targets, cross-entropy for low-cardinality categories, and InfoNCE with sampled negatives for high-cardinality targets | Standalone abnormal-behavior detection; user and merchant embeddings for recommendation |
| [PRAGMA](https://arxiv.org/abs/2604.08649) | Masked tokens, entire events, and values associated with selected semantic field types | Masked reconstruction with cross-entropy and label smoothing, combining within-event, history, and profile context | Linear probes on frozen record-level embeddings or low-rank adaptation; evaluated on credit scoring, fraud detection, recommendation, and customer lifetime value |
| [PANTHER](https://arxiv.org/abs/2510.10102) | Subsequent behavioral tokens; alignment of users with similar payment behavior | Autoregressive next-behavior prediction plus a contrastive objective for user representations | Cached profile embeddings combined with current context, recent behavior, and prediction-deviation features in a lightweight fraud detector |
| [nuFormer](https://arxiv.org/abs/2507.23267) | Next tokens within and across transactions in concatenated histories | Autoregressive next-token pretraining; supervised Joint Fusion adaptation uses cross-entropy for binary classification | Final non-padding token state provides a user representation; Joint Fusion combines it with tabular features, with LoRA for memory-efficient Transformer adaptation |
| [SeqLLM](https://arxiv.org/abs/2608.03063) | Behavior-to-text alignment and multi-event reasoning, followed by future-event prediction and merchant risk decisions | Alignment tasks precede task-prefixed supervised fine-tuning; autoregressive NLL is computed only on response tokens, followed by fine-tuning on labeled merchant risk examples | Joint model for merchant screening; pretrained behavior-token embeddings initialize a downstream fraud detector |
| [Large Payments Model (LPM)](https://arxiv.org/abs/2611.15814) | Independent: masked fields, related field groups, and lifecycle-dependent outcomes. Sequence: current-transaction outcomes and next-event attributes | Independent: cross-entropy, mean-squared error, or focal loss according to target type and imbalance. Sequence: weighted dense supervision, withholding targets unavailable at the relevant decision point | Direct prediction, transaction and field embedding reuse, lightweight adaptation, and optional distillation |
| [KumoRFM-2](https://arxiv.org/abs/2604.12596) | Query targets across databases and tasks, conditioned on labeled examples and time-consistent relational subgraphs | Task-conditioned target prediction, with pretraining progressing from single-table tasks to relational structures using synthetic and real-world data | In-context classification and regression; optional fine-tuning when task-specific data exceeds context capacity |

### Transaction tokenization: shared goals and different units

| Model | Tokenization unit and representation | Distinction and trade-off |
| --- | --- | --- |
| [PANTHER](https://arxiv.org/abs/2510.10102) | One behavioral token represents a combination of payment channel, discretized amount, merchant category, and risk level | Short sequences but a combinatorially growing vocabulary: about 2 million possible combinations, pruned to the 60,000 most frequent, covering over 96% of historical transactions; remaining combinations share an `[UNK]` token |
| [SeqLLM](https://arxiv.org/abs/2608.03063) | Dedicated behavioral tokens represent individual field–value pairs; a residual projector maps their embeddings into the LLM semantic space | Events share field tokens and can express previously unseen combinations, trading combination-level vocabulary entries for multiple field-level tokens |
| [PRAGMA](https://arxiv.org/abs/2604.08649) | Semantic keys, type-specific value tokens, and temporal coordinates; numerical buckets, categorical tokens, and subword-tokenized text | Separates field semantics, values, and time, supporting token-, event-, and semantic-type-level masking |
| [nuFormer](https://arxiv.org/abs/2507.23267) | Specialized numerical and temporal tokens combined with subword-tokenized transaction descriptions | Represents structured attributes and text in compact per-transaction sequences; next-token learning captures dependencies within and across events |

These approaches preserve transaction structure without verbose text serialization, while trading vocabulary size against sequence length and compositional generalization. TransactionGPT, TREASURE, and LPM instead construct continuous field or transaction representations, avoiding a discrete vocabulary entry for every complete transaction configuration; this does not preclude categorical ID embeddings.

### Merchant identity: embedding storage and prediction cost

| Aspect | TransactionGPT | TREASURE |
| --- | --- | --- |
| Merchant representation | Explicitly learned merchant-ID embeddings | Explicitly learned merchant-ID embeddings |
| Scaling mechanism highlighted in the survey | **Compositional embeddings:** multiple hashes map a merchant ID to shared embedding entries, whose vectors are aggregated | **InfoNCE prediction:** sampled negatives are shared across transactions and time steps |
| Main cost addressed | Embedding parameters and storage through parameter sharing | High-cardinality prediction cost, avoiding full-vocabulary logits at every training step |

TransactionGPT's compositional embeddings are distinct from its **virtual tokens**, which compress information and connect the metadata, feature, and temporal stages in its 3D-FMT architecture. Embedding compression alone does not eliminate full-vocabulary prediction cost.

The survey identifies parameter sharing as a possible complement to PANTHER-style vocabulary pruning: it can retain more distinct token IDs with fewer trainable parameters. Extending this principle to other tokenizers remains a research direction. PANTHER uses merchant categories, while nuFormer's main formulation uses amounts, dates, and descriptions rather than a dedicated merchant-ID embedding table; these representations differ from learning individual merchant identities.

</details>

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

This repository contains an overview of the survey, selected references, and figures. The full manuscript is available on [arXiv](https://arxiv.org/abs/2612.06555). See the [figure gallery](FIGURES.md) for the five figures from the survey with embedded attribution, sharing PNGs, and vector PDFs with clickable links. Training code, model checkpoints, and transaction datasets are not included.

```text
.
├── README.md
├── citation.bib
├── FIGURES.md
└── assets/
    ├── timeline.{png,pdf}
    ├── modalities.{png,pdf}
    ├── taxonomy.{png,pdf}
    ├── architectures.{png,pdf}
    ├── graph-archetypes.{png,pdf}
    └── modalities-connected.{png,pdf}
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
  eprint = {2612.06555},
  archivePrefix = {arXiv},
  primaryClass = {cs.AI},
  url    = {https://arxiv.org/abs/2612.06555}
}
```

## Scope and Attribution

This survey organizes technical research through a Data–Model–Task framework. References to organizations and their work provide scholarly attribution and technical context; they do not imply endorsement or commercial ranking. Reported results should be interpreted within their original sources and evaluation settings, rather than as independent validation or like-for-like comparisons.
