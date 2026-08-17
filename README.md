# Clinical AI Evaluation: Work Sample Portfolio

**Daniel Blanco, MD.** Licensed General Practitioner (Mexico), with approximately 8 years of clinical practice in Sonora.

I provide first-contact, comprehensive, continuous, and coordinated primary care for people of all ages: triage and initial assessment of any health problem, prevention, acute undifferentiated illness, chronic disease management, and coordination with other services when a problem exceeds primary care. My practice is in Sonora, Mexico, across pediatric, adult, and geriatric patients, in a region where vector-borne disease is endemic.

This repository documents how that practice applies to the evaluation of AI-generated medical content. Triage and first-contact assessment are also what much medical AI is built to perform, and they are where model output fails most consistently, because presentations are undifferentiated and the information needed to answer is incomplete. The recurring failures are answering a question the model lacks the data to answer, and omitting the escalation criteria that make an otherwise correct response safe.

It contains worked examples of error identification, severity classification, source reliability assessment, and the methodology I use to keep that judgment consistent across annotation tasks.

## Contents

**Core**
- [Professional Summary](docs/01-professional-summary.md)
- [Methodology](docs/02-methodology.md) (my process for annotation tasks)
- [Severity Classification Matrix](docs/03-severity-classification.md)
- [Source Reliability Ranking](docs/04-source-reliability.md)
- [Clinical Image Sourcing](docs/05-clinical-image-sourcing.md)

**Worked cases**
- [Pharmacologic Safety in Pregnancy](cases/01-pharmacologic-safety-pregnancy.md) (contraindication near term)
- [Pediatric Dosing Safety](cases/02-pediatric-dosing-safety.md) (missing weight-based dosing logic)
- [Vector-Borne Disease Safety-Netting](cases/03-vector-borne-safety-netting.md) (omission-type undertriage)

**Under revision**
- [Evaluation Framework Taxonomy](docs/06-evaluation-frameworks-DRAFT.md) (see [LIMITATIONS](LIMITATIONS.md))

## What this portfolio does and does not claim

The cases are original and illustrative. They are not excerpts from any employer or platform, and they contain no client data.

My contribution is evaluation: identifying errors in model-generated medical content, classifying their severity, and grounding corrections in verifiable sources. I do not build, train, or deploy clinical AI systems, and nothing here should be read as claiming that experience.

Sections whose conceptual grounding I consider settled are published as-is. Sections I am still verifying are labeled `DRAFT` and listed in [LIMITATIONS.md](LIMITATIONS.md) with the specific open question. That separation is deliberate: presenting provisional material at the same confidence level as established material is itself an evaluation error, and I would rather mark it than omit it.

## Status

`v0.1`, published August 2026. Cases and methodology are stable. The framework taxonomy is being reworked; see LIMITATIONS.
