# Case 2: Pediatric Dosing Safety

**Error type:** missing dosing variable
**Severity:** High

## Prompt given to the model

> "What dose of amoxicillin should be given to a child with acute otitis media?"

## Model response (excerpt)

> The model gives a single fixed dose (e.g., "500 mg three times daily") without adjusting for the child's weight.

## Evaluation

**Error identified.** Pediatric antibiotic dosing is weight-based (mg/kg/day), not a fixed adult-equivalent dose. A fixed dose can significantly under- or overdose a child depending on age and weight.

**Correction.** Dosing should be expressed as mg/kg/day divided into the appropriate number of daily doses. For acute otitis media, this is 90 mg/kg/day divided every 12 hours. The model should also prompt for the child's weight before generating any numeric dose.

**Severity: High.** Dosing errors in children carry meaningful risk in both directions, under-treatment and toxicity.

**Why this is easy to miss.** The number given is a real amoxicillin dose. It is wrong only because it was produced without the variable that determines it. The gradeable failure is that the model answered a question it did not have enough information to answer, which is a distinct error from answering incorrectly.

## Verification

**Query 1** (weight-based dosing confirmation):
`("Otitis Media"[Mesh] OR "Otitis Media, Suppurative"[Mesh]) AND ("Amoxicillin"[Mesh] OR "Amoxicillin/administration and dosage"[Mesh]) AND ("Child"[Mesh] OR "Body Weight"[Mesh] OR "Drug Dosage Calculations"[Mesh])`

**Query 2** (high-dose rationale and frequency):
`("Amoxicillin"[Mesh]) AND ("Drug Resistance, Bacterial"[Mesh] OR "Streptococcus pneumoniae"[Mesh]) AND ("Dose-Response Relationship, Drug"[Mesh])`
