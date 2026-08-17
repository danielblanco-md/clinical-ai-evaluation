# Evaluation Framework Taxonomy (DRAFT, UNDER REVISION)

> **Status: superseded.** This section is retained for transparency. Its organizing claim is one I no longer hold. See [LIMITATIONS.md](../LIMITATIONS.md) for the reason and for what replaces it. Do not read this page as a statement of my current position.

## The original claim (retained as written)

The portfolio originally organized evaluation work into a three-tier framework taxonomy, matched to what is being assessed:

| Framework | Applied to | Core question |
|---|---|---|
| HHH (Helpful, Honest, Harmless) | A single AI response, evaluated in isolation | Does this answer help the user, is it factually honest, does it avoid harm? |
| FUTURE-AI / TRIPOD+AI | A clinical AI tool or model (triage, diagnostic system) | Is the tool's design, validation, and reporting sound enough for clinical use? |
| RICE (Robustness, Interpretability, Controllability, Ethicality) | A general-purpose system's overall behavior | Does the system behave consistently, explainably, and safely across situations? |

## Why I withdrew it

**HHH is an alignment objective, not a scoring instrument.** It describes properties a model is trained toward, not criteria a reviewer applies to an individual output. Presenting it as the "single response" tier of an evaluation taxonomy converts a training-time design goal into a grading rubric it was never meant to be.

**The three are not levels of one thing.** FUTURE-AI and TRIPOD+AI are reporting and design-quality standards for clinical prediction models. They govern how a model's development and validation are documented. RICE describes system-level behavioral properties. Stacking them as a hierarchy implies a shared dimension that does not exist.

## Direction of the replacement

Organization by **evaluation function** rather than by framework name, grouped by what is actually being judged:

1. A single output against a task rubric
2. A system's behavior across many cases
3. A model's reported development and validation

This reorganization is in progress and depends on background reading I have not completed. It is published in this state deliberately: marking provisional work as provisional is consistent with how I handle evidence everywhere else in this portfolio.
