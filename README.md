# Human-Inspired Category Exception Learning

**Minwoo Kang** · Independent undergraduate research, Yonsei University (2025)

**December 2026 update** · Follow-up research in progress

[Undergraduate paper (PDF)](papers/undergraduate-research-2025.pdf) · [Selected results (CSV)](results/preliminary-results-2026.csv) · [Figure (PNG)](figures/model-comparison.png)

**Can a model learn exceptions without losing the rule?** A whale looks like a fish but belongs to the mammal category. After learning that example, can a model recognize an unfamiliar whale and still classify fish correctly?

## The undergraduate study · 2025

I began this project in the Department of Software Engineering at Yonsei University. Inspired by [Xie and Mack (2024)](https://doi.org/10.3758/s13423-024-02501-8), I studied how models distinguish exceptions from regular examples and group related exceptions together. The paper compares a baseline neural network, a hierarchical model, and [SUSTAIN](https://doi.org/10.1037/0033-295X.111.2.309).

[**Human-Inspired Computational Models for Category Exception Learning: From Pattern Differentiation to Hierarchical Integration**](papers/undergraduate-research-2025.pdf)

Minwoo Kang · Undergraduate research paper · 14 pages

## Preliminary results · 2026

I added a **Selective Memory** model to test whether remembering past mistakes helps a model recognize new exceptions. This follow-up uses a new two-category task. Its accuracy scores are not directly comparable to those in the 2025 paper.

Each model first learned from regular examples, then from a mix of regular examples and exceptions. I tested the models on items withheld from training. The table shows mean accuracy at the end of training across **100 synthetic tasks**. Within each task, regular items and exceptions had the same distribution of distances to the nearest category prototype.

![Mean accuracy on new items. Hierarchical scored highest on regular items, while SUSTAIN scored highest on exceptions.](figures/model-comparison.png)

| Model | New regular items | New exceptions |
| --- | ---: | ---: |
| Baseline | 80.75% | 28.70% |
| Hierarchical | 91.20% | 45.60% |
| SUSTAIN | 77.00% | 73.00% |
| **Selective Memory** | **89.25%** | **67.00%** |

On new exceptions, Selective Memory outperformed the baseline by **38.30 percentage points**. SUSTAIN scored highest on new exceptions, while Selective Memory scored higher than SUSTAIN on new regular items.

**Did the model keep the rule?** That requires comparing the same model before and after it learned exceptions. Selective Memory lost accuracy on regular items during the second stage, so preserving the original rule remains an open problem.

## What comes next

I am investigating when memory helps and when it leads a model to retrieve a misleading example. I am also studying how large language models respond to exceptions in context. [Xie and Mack’s 2026 study](https://doi.org/10.1523/JNEUROSCI.1950-25.2026) motivates this work. The results above measure classification behavior and cannot establish that a model uses the same mechanisms as the human brain.

## Availability

This preview includes the undergraduate paper, a figure, and four rows of aggregate results. The source code, model weights, individual records, and full experiment logs remain outside this release.
