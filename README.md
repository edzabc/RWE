# FHIR → OMOP CDM → OHDSI: an end-to-end real-world evidence pipeline

This repository converts synthetic EHR data (Synthea FHIR R4) into the
**OMOP Common Data Model v5.4**, checks it with the OHDSI
**DataQualityDashboard**, and runs the OHDSI analytics stack on it: cohort
definitions and diagnostics, characterization, treatment pathways,
self-controlled case series with empirical calibration, a new-user cohort
study, and a complete study packaged with **Strategus**. Everything runs on an
HPC cluster with Slurm, without admin rights.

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
DataQualityDashboard           →  03_run_dqd.R
   ▼
SCCS, calibration, phenotypes  →  04–08 (cluster/)
   ▼
Cohorts (Capr), CohortDiagnostics, Characterization, pathways  →  ohdsi/p3_*
   ▼
CohortMethod, SCCS, full study in Strategus  →  ohdsi/p4_*
```

## Where to find the results

All results of the 1,000-patient run are in [`results/synthea1000/`](results/synthea1000/),
as one zip per analysis step. Download a zip from GitHub (**Download raw file**)
and unzip it. Every file is aggregate; there are no patient-level rows.

| Zip file | Section below | Produced by | Main files inside |
|---|---|---|---|
| `01_data_quality.zip` | [Results](#results-synthea-964-patients) | `cluster/03_run_dqd.R` | DataQualityDashboard results (`*.json`); open with DQD's `viewDqDashboard()` |
| `02_sccs_checks.zip` | [Case study](#case-study-a-negative-control-exposes-hidden-bias), step 1 | `cluster/04_sccs.R` | `estimates.csv` (IRRs), `exposure_centered.png`, `age_spans.png` |
| `03_calibration.zip` | [Case study](#case-study-a-negative-control-exposes-hidden-bias), step 2 | `cluster/05_calibration.R` | `negative_controls.csv`, `ci_calibration_evaluation.csv`, `negative_controls_null.png`, `ci_calibration_effect.png` |
| `04_cohort_summary.zip` | [COHORT_SUMMARY.md](COHORT_SUMMARY.md) | `cluster/07_cohort_summary.sql`, `cluster/08_cohort_plots.R` | `1_demographics.csv` … `5_followup.csv`; `figures/1_age_sex_pyramid.png` … `7_followup_length.png` |
| `05_cohorts.zip` | [Cohorts](#phase-3-cohorts-diagnostics-and-characterization) | `ohdsi/p3_1_cohorts.R` | `cohort_counts.csv`; `definitions/*.json` (Circe cohort definitions, loadable in ATLAS) |
| `06_cohort_diagnostics.zip` | [Cohort diagnostics](#phase-3-cohorts-diagnostics-and-characterization) | `ohdsi/p3_2_cohort_diagnostics.R` | CohortDiagnostics export (zip) and `MergedCohortDiagnosticsData.sqlite`; open with `CohortDiagnostics::launchDiagnosticsExplorer()` |
| `07_characterization.zip` | [Characterization and pathways](#phase-3-cohorts-diagnostics-and-characterization) | `ohdsi/p3_3_characterize.R`, `ohdsi/p3_4_treatment_pathways.sql` | `table1_lisinopril_vs_amlodipine.csv`, `incidence_summary.csv`, `characterization_package/*.csv`, `treatment_pathways/pathways.csv` |
| `08_cohort_method.zip` | [Cohort study](#phase-4-population-level-estimation) | `ohdsi/p4_1_cohort_method.R` | `results_summary.csv` (no estimate: see text) |
| `09_strategus.zip` | [Strategus study](#phase-4-population-level-estimation) | `ohdsi/p4_2_strategus.R` | `study_specification.json` (the whole study); one folder of CSVs per module: `CohortGeneratorModule/`, `CohortDiagnosticsModule/`, `CohortMethodModule/`, `SelfControlledCaseSeriesModule/` (`sccs_result.csv`, `sccs_diagnostics_summary.csv`, `sccs_attrition.csv`) |

Strategus and CohortDiagnostics outputs apply OHDSI's minimum cell count of 5
(smaller counts are blanked).

## Results (Synthea, 964 patients)

*Files: `01_data_quality.zip`, `04_cohort_summary.zip`.*

Cohort characteristics at baseline and during follow-up are in
[COHORT_SUMMARY.md](COHORT_SUMMARY.md): a middle-aged type 2 diabetes cohort
(98% prevalent), 4,367 person-years of follow-up (median 4.6 years).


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
- **Data quality:** all DataQualityDashboard checks pass except one documented
  finding: `MEASUREMENT.unit_concept_id` completeness (9.5%). It consists
  entirely of dimensionless results (pain scores, logMAR visual acuity, INR, pH,
  specific gravity, qualitative results), whose units are intentionally left
  empty rather than assigned arbitrary concepts.

## Case study: a negative control exposes hidden bias

*Files: `02_sccs_checks.zip` (step 1), `03_calibration.zip` (step 2).*

**Question.** Does a self-controlled case series (SCCS) on this database give
the right answer when the truth is known? Synthea has no real drug side
effects, so metformin vs viral sinusitis is a *negative control*: the true
incidence rate ratio (IRR) is 1.

**1. A 15-fold "risk" from data provenance, not pharmacology**

| Step | IRR (95% CI) | Finding |
|---|---|---|
| First run | 14.9 (11.4–19.5) | Diagnostics failed: pre-exposure IRR 2.4, time stability |
| Observation period fixed | 12.1 (9.0–16.2) | Synthea keeps decades-old diagnosis dates but exports the full record (vitals, labs, prescriptions) only from 2019. Observation started at the old dates, adding ~45 years per person in which no event could be recorded. Now starts at the first vital sign/lab. |
| Exposure as continuous use | 3.0 (1.4–7.3) | Synthea records a prescription only at visits; 30-day exposures made "exposed" mean "recently saw a doctor" (sinusitis was 8× more frequent in the 2 weeks after an era start). Renewals within a year merged into continuous use. |

Neither problem was flagged by any DataQualityDashboard check. Both were found
by asking what period, and what behaviour, the data actually represent.

**2. Measuring the remaining bias: empirical calibration**

36 negative controls (each common drug × viral sinusitis and acute viral
pharyngitis), plus positive controls by imputation (true IRR 1.5, 2, 4):

| Measure | Before calibration | After calibration |
|---|---|---|
| Systematic error (empirical null, log scale) | mean 0.40, SD 0.27 (≈1.5× inflation) | — |
| EASE | 0.42 (fails the 0.25 threshold) | — |
| Negative controls with p < 0.05 (expected 5%) | 8% | 0% |
| 95% CI coverage (expected 95%) | 92% | 94% |
| Metformin vs viral sinusitis | 3.0 (1.3–6.8) | 2.0 (0.8–5.4), consistent with no effect |

**Lessons**

- *Choosing controls needs clinical judgement:* amoxicillin was excluded
  because it is prescribed *for* sinusitis and pharyngitis (its IRR was 162).
- *Correlated controls:* six peri-operative drugs (propofol, midazolam,
  rocuronium, ondansetron, cefazolin, protamine) give identical estimates
  because they are given together; they behave as one control.
- *Limitations:* imputed positive controls assume bias does not depend on
  effect size, so coverage is identical at every true effect by construction;
  964 patients give wide intervals. Next: synthesized positive controls on a
  larger Synthea population.

## Phenotype comparison: codes vs clinical evidence

*Results are reported in this section; the queries print them to the job log.*

`06_phenotypes.sql` builds alternative definitions for three conditions and
measures their agreement, treating lab/vital/drug evidence as the reference
(not a gold standard: the point is to understand *why* definitions differ).

| Condition | Code vs evidence | PPV of code | Sensitivity | Main finding |
|---|---|---|---|---|
| Hypertension | BP ≥ 140/90 on 2+ days | 0.39 | 0.87 | All 430 coded patients without high BP are on antihypertensives: treatment masks the evidence |
| Hypertension | BP **or** antihypertensive | 1.00 | 0.83 | 117 of 124 drug-only patients take metoprolol, also used for heart disease: drug-based definitions need indication-specific drugs |
| CKD | eGFR < 60 twice, ≥ 90 days apart | 0.74 | 0.96 | Coded patients with normal eGFR are compatible with early CKD stages defined by albuminuria |
| Anemia | Hemoglobin < 13/12 g/dL on 2+ days | 0.03 | 1.00 | 98.5% carry an anemia code, diagnosed ~32 years earlier and never closed, with normal hemoglobin: "ever coded" is not "current disease" |

Other lessons:

- **Retired codes break concept sets.** The eGFR LOINC code in the source data
  is retired in the current vocabulary; until concept sets followed "Maps to",
  CKD patients appeared to have no eGFR at all.
- **Synthea records each chronic diagnosis once**, so "code on 2+ dates"
  definitions behave very differently from real EHRs.
- **Timing comparisons reflect the data window**: diagnosis dates go back
  decades, but labs exist only from 2019.

The SQL looks up concepts by SNOMED, LOINC and RxNorm codes, so it runs
unchanged on other OMOP databases (next: MIMIC-IV).

## Phase 3: cohorts, diagnostics and characterization

*Files: `05_cohorts.zip`, `06_cohort_diagnostics.zip`, `07_characterization.zip`.*

**Cohorts** were defined in R with Capr (Circe JSON, the same format ATLAS
uses) and generated with CohortGenerator:

| Cohort | Persons | Note |
|---|---:|---|
| Type 2 diabetes | 964 | Diagnosis at any time before entry |
| Hypertension | 701 | |
| Lisinopril, new users | 26 | 365 days without prior use |
| Amlodipine, new users | 16 | |
| Lisinopril, any use | 511 | Used for the SCCS |
| Myocardial infarction | 41 | |
| Hyperkalemia | 0 | Synthea never produces it (no potassium > 5.5) |

Five negative control outcomes (viral sinusitis and others) were generated
for calibration. An acute MI phenotype from the OHDSI PhenotypeLibrary was
added for comparison.

**What CohortDiagnostics showed:**

- *Disease cohorts first matched only 38–40 people.* Diagnoses dated before
  the 2019 record start fell outside the observation period, so the entry
  event was missed. Entry at the start of observation, with a look-back that
  ignores the observation period, recovered 964 and 701, matching the
  database counts.
- *Incidence is inflated in 2019–2020*, because prevalent cases enter when
  the record starts. New-user cohorts have no entries in 2019, because of
  the 365-day washout.
- *Visit context:* 5 lisinopril new users started at an inpatient visit.

**Treatment pathways** (701 hypertension patients, all treated, mean 1.17
treatment lines): the "first line" is the regimen in use when the record
starts. 61% are already on combinations and 19% on triple therapy, so true
first-line choice cannot be observed. Nearly every second line is metoprolol.
TreatmentPatterns removed all records at its minimum-era filter on this data,
so the pathways were computed in SQL (`p3_4_treatment_pathways.sql`).

## Phase 4: population-level estimation

*Files: `08_cohort_method.zip`, `09_strategus.zip`.*

The complete study is packaged with **Strategus 1.6.0**
(CohortMethod 6.0.3, SelfControlledCaseSeries 6.1.5) as one JSON
specification, `study_specification.json`. That one file is what an OHDSI
network study sends to every participating site. Here it was executed on the
Synthea CDM: four modules (CohortGenerator, CohortDiagnostics, CohortMethod,
SCCS), each writing its own results.

**New-user cohort study (lisinopril vs amlodipine): no estimate.** After
exclusions, 23 vs 9 new users remained. The propensity model could not
converge (Cyclops `POOR_BLR_STEP`), even with a reduced covariate set, so
matching produced no pairs and no hazard ratio was estimated. The design is
ready for a larger database; it is not forced to produce a number here.

**SCCS: acute MI after lisinopril.** 41 MI cases, 35 after the 180-day naive
period, 22 of them ever exposed.

| Result | Value |
|---|---|
| IRR (95% CI) | 1.33 (0.24–8.36), p = 0.76 |
| Time stability | Pass |
| Event-observation dependence | Pass |
| Rare outcome (4.3%) | Pass |
| Minimum detectable relative risk | 3.5, pass |
| **Event-exposure dependence** | **Fail**: lisinopril starts are 6–99× more likely *after* an MI |
| Unblinded | **No** |

SCCS assumes that the outcome does not change later exposure. Here it does:
ACE inhibitors are started after a heart attack as standard care. The
diagnostic catches this, and under OHDSI's rules the estimate stays blinded.
On data with no true effects, both Phase 4 analyses end where they should:
the diagnostics stop a misleading estimate from being reported.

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
- **Observation periods** start at each person's first vital sign or lab
  result, when Synthea's full record begins, not at old diagnosis dates
  (see the case study).
- **Eras.** drug_era at ingredient level (via CONCEPT_ANCESTOR) and
  condition_era, with a 30-day persistence window by default
  (`--drug-era-gap` to change it).

## Repository contents

| Path | Purpose |
|---|---|
| `etl/profile_fhir.py` | Profiles FHIR bundles: resource counts, code systems, date range |
| `etl/fhir2omop.py` | FHIR R4 → OMOP CDM v5.4 ETL (standard library only) |
| `cluster/01_start_postgres.sh` | Starts a password-protected, user-level PostgreSQL server |
| `cluster/02_create_and_load.sh` | Creates CDM tables, loads vocabulary and data, adds keys/indexes |
| `cluster/03_run_dqd.R` | Runs DataQualityDashboard and lists failed checks |
| `cluster/04_sccs.R` | Self-controlled case series with diagnostics (options: `ERA_GAP`, `RISK_START`) |
| `cluster/05_calibration.R` | Negative/positive controls and empirical calibration |
| `cluster/06_phenotypes.sql` | Phenotype comparison: codes vs labs, vitals and drugs |
| `cluster/07_cohort_summary.sql`, `cluster/08_cohort_plots.R` | Baseline and follow-up summaries and figures ([COHORT_SUMMARY.md](COHORT_SUMMARY.md)) |
| `cluster/run_*.slurm` | Batch jobs; all share one database, so they run one at a time (`--dependency=singleton`) |
| `ohdsi/ohdsi_common.R` | Connection, schemas and cohort IDs shared by the OHDSI scripts |
| `ohdsi/p3_1_cohorts.R` | Cohort definitions (Capr), negative controls, cohort generation |
| `ohdsi/p3_2_cohort_diagnostics.R` | CohortDiagnostics |
| `ohdsi/p3_3_characterize.R`, `ohdsi/p3_4_treatment_pathways.sql` | Characterization, CohortIncidence, treatment pathways |
| `ohdsi/p4_1_cohort_method.R` | New-user cohort study with propensity score matching |
| `ohdsi/p4_2_strategus.R` | The whole study as one Strategus specification |
| `ohdsi/p5_method_evaluation.R`, `ohdsi/p6_faers_disproportionality.py` | Method evaluation and FAERS (next steps; need more data) |
| `ohdsi/run_r.slurm` | Runs any OHDSI script as a batch job: `sbatch run_r.slurm p3_1_cohorts.R` |
| `PHASES.md` | Step-by-step guide to the OHDSI phases, including ATLAS (Broadsea) |
| `results/synthea1000/*.zip` | Results of the 1,000-patient run ([guide above](#where-to-find-the-results)) |

## Quick start

Requirements: conda, an Athena vocabulary download (SNOMED, LOINC, RxNorm,
RxNorm Extension, CVX; UCUM is included automatically), and Synthea FHIR output.

```bash
conda create -n omop -c conda-forge python=3.11 postgresql openjdk=17 r-base r-rjava r-remotes
conda activate omop
Rscript -e 'install.packages(c("DatabaseConnector","CommonDataModel","SelfControlledCaseSeries"));
            remotes::install_github("OHDSI/DataQualityDashboard")'

cd cluster
VOCAB=/path/to/athena sbatch run_omop.slurm selected1000.zip
cd ../ohdsi
sbatch run_r.slurm p3_1_cohorts.R      # then p3_2 ... p4_2, one job each
```

## Limitations

- Synthea data are synthetic: they contain **no real drug–outcome effects**,
  so any association found is bias, which makes them useful for testing
  methods and pipelines, not for clinical conclusions.
- Synthea FHIR prescriptions carry no stop date; drug exposure length uses
  the supply duration when present, otherwise a configurable default (30 days).
- care_site, provider, cost and payer tables are not populated yet.

## Roadmap

- [x] Negative controls, imputed positive controls and empirical calibration (SCCS)
- [x] Cohorts (Capr), CohortDiagnostics, characterization, treatment pathways
- [x] New-user cohort study (CohortMethod) and SCCS packaged in Strategus
- [ ] Larger Synthea population (CSV export + ETL-Synthea) so that the cohort
      study and SCCS have enough patients
- [ ] Synthesized positive controls (MethodEvaluation) and a comparison of
      SCCS with the new-user cohort design
- [x] Phenotype comparison (codes vs clinical evidence) on Synthea
- [ ] Same phenotype package on MIMIC-IV in OMOP; CohortDiagnostics and
      PheValuator
- [ ] Pharmacovigilance comparison: FAERS disproportionality vs OMOP-based SCCS
      for the same drug–event pair

## References

- OHDSI. *The Book of OHDSI.* https://book.ohdsi.org
- OMOP CDM v5.4: https://ohdsi.github.io/CommonDataModel/
- HADES: https://ohdsi.github.io/Hades/
- Synthea: https://synthetichealth.github.io/synthea/

## Data note

No patient-level data or vocabulary files are included; `results/` holds
aggregate results only. Synthea output is synthetic and contains no personal
health information. Athena vocabularies are subject to
their own licences and must be downloaded separately.
