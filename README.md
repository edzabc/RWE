# FHIR → OMOP CDM → OHDSI: an end-to-end real-world evidence pipeline

This repository converts synthetic EHR data (Synthea FHIR R4) into the
**OMOP Common Data Model v5.4**, checks it with the OHDSI
**DataQualityDashboard**, and runs a first **pharmacovigilance-style
analysis** (self-controlled case series) with OHDSI HADES tools. Everything
runs on an HPC cluster with Slurm, without admin rights.

The aim is to show the full path a real-world data team follows: source data
→ standardized data → quality assessment → evidence generation.

## Pipeline

```
Synthea FHIR bundles (.zip)
   │  fhir2omop.py        FHIR → OMOP v5.4 CSVs, vocabulary mapping, eras
   ▼
PostgreSQL (user-level server on a compute node)
   │  02_create_and_load.sh   official CDM DDL, Athena vocabulary, data, indexes
   ▼
DataQualityDashboard  →  03_run_dqd.R
   ▼
Self-controlled case series  →  04_sccs.R
```

## Results (Synthea, 964 patients)

| OMOP table | Rows |
|---|---:|
| visit_occurrence | 50,163 |
| condition_occurrence | 12,403 |
| drug_exposure | 100,856 |
| procedure_occurrence | 50,416 |
| measurement | 843,817 |
| observation | 25,832 |
| drug_era / condition_era | 36,088 / 12,403 |

- **Vocabulary mapping:** 99.9% of clinical events mapped to standard concepts
  (2 distinct unmapped codes).
- **Data quality:** 2,292 of 2,294 DataQualityDashboard checks passed (99.9%),
  with 0 conformance and 0 plausibility failures. The two remaining
  completeness findings concern unit mapping and are addressed in the latest
  ETL version.

## Design decisions

These follow OHDSI conventions and were driven by the DQD findings:

- **Domain-driven routing.** Each record goes to the table that matches its
  *standard concept's domain*, not its FHIR resource type (e.g. a SNOMED
  "procedure" that is a lab test lands in MEASUREMENT; social-history
  "conditions" land in OBSERVATION).
- **Drug allergies are not exposures.** AllergyIntolerance records go to
  OBSERVATION ("Allergy to substance", allergen as value) so a penicillin
  allergy is never counted as penicillin use, which would bias safety analyses.
- **Units.** NULL when no unit exists, 0 only for an unmapped unit; UCUM
  annotations (`{Breaths}/min`) are resolved and Synthea spellings are aligned
  with Athena codes.
- **Visit concepts** are validated against the loaded vocabulary; retired or
  non-standard concepts (e.g. CMS Place of Service *Telehealth*) are replaced
  by their standard equivalent.
- **Eras.** drug_era at ingredient level (via CONCEPT_ANCESTOR) and
  condition_era, both with a 30-day persistence window.

## Repository contents

| File | Purpose |
|---|---|
| `profile_fhir.py` | Profiles FHIR bundles: resource counts, code systems, date range |
| `fhir2omop.py` | FHIR R4 → OMOP CDM v5.4 ETL (standard library only) |
| `01_start_postgres.sh` | Starts a password-protected, user-level PostgreSQL server |
| `02_create_and_load.sh` | Creates CDM tables, loads vocabulary and data, adds keys/indexes |
| `03_run_dqd.R` | Runs DataQualityDashboard and lists failed checks |
| `04_sccs.R` | First self-controlled case series study with diagnostics |
| `run_omop.slurm` | Runs the whole pipeline as one batch job |

## Quick start

Requirements: conda, an Athena vocabulary download (SNOMED, LOINC, RxNorm,
RxNorm Extension, CVX; UCUM is included automatically), and Synthea FHIR output.

```bash
conda create -n omop -c conda-forge python=3.11 postgresql openjdk=17 r-base r-rjava r-remotes
conda activate omop
Rscript -e 'install.packages(c("DatabaseConnector","CommonDataModel","SelfControlledCaseSeries"));
            remotes::install_github("OHDSI/DataQualityDashboard")'

VOCAB=/path/to/athena sbatch run_omop.slurm selected1000.zip
```

## Limitations

- Synthea data are synthetic: they contain **no real drug–outcome effects**,
  so any association found is bias, which makes them useful for testing
  methods and pipelines, not for clinical conclusions.
- Synthea FHIR prescriptions carry no stop date; drug exposure length uses
  the supply duration when present, otherwise a configurable default (30 days).
- care_site, provider, cost and payer tables are not populated yet.

## Roadmap

- [ ] Negative controls and synthetic positive controls (MethodEvaluation),
      comparing SCCS and new-user cohort designs before and after empirical
      calibration
- [ ] Phenotype development and evaluation (CohortDiagnostics, PheValuator)
      on MIMIC-IV in OMOP
- [ ] Pharmacovigilance comparison: FAERS disproportionality vs OMOP-based SCCS
      for the same drug–event pair

## References

- OHDSI. *The Book of OHDSI.* https://book.ohdsi.org
- OMOP CDM v5.4: https://ohdsi.github.io/CommonDataModel/
- HADES: https://ohdsi.github.io/Hades/
- Synthea: https://synthetichealth.github.io/synthea/

## Data note

No data or vocabulary files are included. Synthea output is synthetic and
contains no personal health information. Athena vocabularies are subject to
their own licences and must be downloaded separately.
