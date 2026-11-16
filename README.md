# Clinical concept prompts

This repository contains the clinical concept descriptions used in *Beyond Concept Alignment: A Multi-Level Evaluation of Clinical Concept Interfaces in Medical Vision–Language Models*.

## Files

- [`prompts.csv`](prompts.csv): original descriptions and paired minimal rewrites for 48 concepts across seven datasets. Each concept has three descriptions for each state.
- [`concept_states.csv`](concept_states.csv): the state definitions and exclusions for each concept.

The `positive` and `negative` states denote the two sides of each concept task; they do not always represent disease presence and absence. In NIH ChestX-ray14, an unlisted finding is assigned 0 and does not indicate an explicit negative annotation.

The rewrites form one fixed sensitivity-analysis set and have not been individually reviewed by medical experts. The underlying datasets and models remain subject to their respective owners' terms.
