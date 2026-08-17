# Limitations and Open Questions

Known weaknesses in this portfolio, stated explicitly rather than left for the reader to find.

## 1. The framework taxonomy is under revision

An earlier version of this portfolio organized evaluation work into a three-tier taxonomy: HHH for single responses, FUTURE-AI / TRIPOD+AI for clinical AI tools, and RICE for general system behavior.

I no longer consider that taxonomy sound, for a specific reason: **HHH (Helpful, Honest, Harmless) is an alignment objective that shapes how a model is trained, not an instrument for scoring an individual output.** Treating it as one flattens a training-time design goal into a grading rubric, which is a category error. FUTURE-AI and TRIPOD+AI are reporting and design-quality standards for clinical prediction models; RICE describes system-level properties. These are not three levels of one thing.

The draft of the original section is kept at [docs/06-evaluation-frameworks-DRAFT.md](docs/06-evaluation-frameworks-DRAFT.md) for transparency, clearly labeled.

**What replaces it:** an organization by *evaluation function* rather than by framework name, grouped by what is being judged (a single output, a system's behavior across cases, a model's reported development and validation). That reorganization is in progress and requires background reading I have not finished.

**How this affects the rest of the portfolio:** it does not. The worked cases, the severity matrix, and the methodology do not depend on the discarded taxonomy. Each case identifies an error, classifies severity, and verifies against sources. None of that requires the framework tiers.

## 2. Scope of demonstrated experience

The cases show evaluation of text-based medical responses and image sourcing. They do not demonstrate rubric authoring at scale, inter-annotator agreement work, or adjudication of disagreements between reviewers.

## 3. Cases are illustrative, not audited

The prompts and model responses are constructed to represent error types I encounter, not verbatim transcripts. The clinical reasoning and the search strategies are real; the specific exchanges are written for this document.

## 4. Automated grading

Benchmarks such as HealthBench increasingly score medical model outputs with model-based graders rather than human physicians. This shifts what human clinical evaluation is for (likely toward rubric construction, adjudication of hard cases, and validation of the graders themselves). My positioning within that shift is something I am still working out, and I would rather name it than write around it.
