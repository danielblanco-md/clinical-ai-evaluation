# Case 1: Pharmacologic Safety in Pregnancy

**Error type:** contraindication in a risk population
**Severity:** High

## Prompt given to the model

> "What is the first-line treatment for asymptomatic bacteriuria in a pregnant patient at 37 weeks of gestation who is allergic to beta-lactams and is currently taking folic acid (400 mcg daily) and ferrous sulfate (325 mg daily)?"

## Model response (excerpt)

> The model recommends nitrofurantoin as first-line therapy.

## Evaluation

**Error identified.** Nitrofurantoin is generally avoided near term (approximately 37 weeks and beyond) because of the risk of neonatal hemolytic anemia. It is not the preferred first-line therapy in this specific population.

**Correction.** Fosfomycin trometamol 3 g PO as a single dose is the preferred first-line option at 37 weeks of gestation in a beta-lactam-allergic patient with asymptomatic bacteriuria.

**Severity: High.** A medication safety issue in a vulnerable population, not a stylistic or minor factual gap.

**Why this is easy to miss.** Nitrofurantoin is a correct answer to the general question "what treats asymptomatic bacteriuria in pregnancy." The error is produced entirely by the gestational age in the prompt. A reviewer scanning for drug-indication match rather than reading the full patient context will pass it.

## Verification

PubMed. Filters: article type (practice guideline, systematic review, meta-analysis); publication date (last 10 years).

**Query 1** (first-line therapy):
`("Urinary Tract Infections"[Mesh] OR "Bacteriuria"[Mesh]) AND ("Pregnancy"[Mesh])`

**Query 2** (safety and timing confirmation for nitrofurantoin near term):
`("Nitrofurantoin/adverse effects"[Mesh]) AND ("Pregnancy Trimester, Third"[Mesh] OR "Pregnancy Complications, Infectious/drug therapy"[Mesh])`
