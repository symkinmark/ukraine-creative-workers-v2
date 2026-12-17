# Observed Age at Death Among Ukrainian Creative Workers Under Soviet Occupation: A Quantitative Study Using the Encyclopedia of Modern Ukraine

**Mark Symkin** | Independent Researcher | 2026

**Version:** V3.0 (Dataset: esu_creative_workers_v2_6.csv | N=8,585 analysable | All 184 numeric checks verified)

---

## Abstract

This study examines whether Ukrainian creative workers who emigrated from Soviet-controlled Ukraine lived longer than those who remained, using biographical data from the Encyclopedia of Modern Ukraine (ESU). The dataset covers 16,215 entries scraped from esu.com.ua, of which 8,585 deceased individuals with complete birth and death years form the analysable cohort. Workers are classified into four groups: *migrated* (left Soviet territory permanently; n=1,323), *non-migrated* (remained in Soviet Ukraine; n=5,957), *internal transfer* (moved within the USSR; n=1,111), and *deported* (forcibly relocated by the Soviet state; n=194).

Migrants died on average **3.98 years** later than non-migrants (75.43 yrs vs 71.45 yrs; Cohen's d=0.292; Cliff's δ=0.18; p<0.001). This gap persists across birth cohorts, professions, and genders, and survives propensity-score matching (3.43 yrs; 95% CI: 2.38–4.51). The primary finding is robust to a 10% AI classification error rate.

The strongest signal is among deported workers, who died 22.02 years earlier than non-migrants (mean age 49.43 yrs; Cohen's d=1.613; p<0.001), with peak excess mortality at ages 40–50 (time-varying Cox hazard ratio: 1.86). The internal transfer group shows no significant difference from non-migrants (+0.36 yrs, p=0.267), functioning as a within-Soviet control condition. This null result supports the interpretation that geographic movement per se does not explain the migrant advantage — only exit from Soviet control does.

Cox proportional hazards modelling yields an adjusted hazard ratio of 0.777 (95% CI: 0.730–0.828) for migrants relative to non-migrants, meaning migrants had approximately 22% lower instantaneous mortality risk at any given age. AI classification quality was validated against a complete 200-entry stratified review, confirming an error rate of 3.2%. The ESU's known coverage bias (favouring culturally prominent figures) means the current 3.98-year estimate is a conservative lower bound.

---

## 1. Introduction

The Soviet occupation of Ukraine — conventionally dated from the consolidation of Bolshevik control in 1920 through Ukrainian independence in 1991 — was characterised by systematic state violence against Ukrainian cultural and intellectual life. Policies of Russification, enforced collectivisation, mass executions, forced labour, and ideological surveillance were not applied uniformly across Soviet society but were deployed with particular intensity against groups whose work produced and transmitted national identity: writers, poets, visual artists, composers, theatre directors, architects, and other creative workers.

The period known in Ukrainian historiography as the "Executed Renaissance" (*Розстріляне Відродження*, *Rozstriliane Vidrodzhennia*) — roughly 1917 to 1941 — saw the near-total physical destruction of an entire generation of Ukrainian cultural figures. Scholars and artists including Mykola Zerov, Les Kurbas, Valerian Pidmohylny, and hundreds of others were arrested, tortured, imprisoned in the Gulag system, or executed outright during the Stalinist terror campaigns of the 1930s; others, such as Mykola Khvylovy (who took his own life in 1933 as the arrests began), were driven to suicide. The Great Terror of 1937–1938 was particularly lethal: Ukrainian cultural workers were disproportionately targeted as potential vectors of "bourgeois nationalism." Between 27 October and 4 November 1937 alone, 1,111 prisoners of the Solovki special prison were shot at Sandarmokh in Karelia; roughly 290 of them were Ukrainians, among them many of the leading writers, artists and scholars of the 1920s (Dmitriev 1999). Survivors of these purge cohorts faced ongoing surveillance, forced recantations, and the permanent threat of rearrest.

Against this backdrop, emigration was not merely an economic or personal choice — for many Ukrainian creative workers, it was the difference between survival and destruction. Those who managed to leave — primarily through displacement during the First World War (Wave 1: pre-1922), wartime evacuation (Wave 2: 1939–45), or post-war displacement (Wave 3: 1946–91) — ended up in diaspora communities in Western Europe, North America, and Australia. Those who stayed faced a fundamentally different risk environment.

Quantitative study of this mortality toll has been limited. Historical demography of Soviet persecution has relied heavily on archival records — many still restricted or destroyed — and has focused more on aggregate victim counts than on comparative mortality across survivor groups. Qualitative accounts of Soviet cultural repression are extensive and well-documented (Snyder 2010; Applebaum 2003; Conquest 1968; Grabowicz 1981; Shkandrij 1992), but almost no systematic quantitative evidence exists for the demographic consequences of Soviet cultural policy at the level of an entire professional class. The question is tractable: the Encyclopedia of Modern Ukraine (ESU) provides biographical data for thousands of creative workers, including birth and death years for the vast majority. If the mortality gap is large and robust, it constitutes quantitative corroboration of what historians have documented through archival and testimonial evidence — not merely for individual victims, but for an entire professional class.

The central research question of this study is: **Did Ukrainian creative workers who emigrated from Soviet-controlled territory live measurably longer than those who remained?** We find that they did — by 3.98 years — and that this gap constitutes the first large-scale quantitative evidence of the demographic cost of Soviet cultural policy for an entire professional class. The finding is not driven by a single profession, cohort, or region; it survives regression adjustment and propensity score matching; and it is specific to exit from Soviet jurisdiction — workers who moved within the USSR gained no advantage. The most severe signal is among workers deported by the Soviet state, who died on average 22 years earlier than non-migrants, with peak mortality concentrated in a single year: 1937.

This is not a study of happiness, artistic output, or political freedom — it is a study of survival, measured in years of life. We use age at death as a single quantifiable outcome that collapses complex processes (physical safety, political persecution, access to nutrition and medical care, psychological stress, occupational disruption) into a single observable variable.

We approach this question with awareness of its political sensitivity. The quantification of repression is not a neutral exercise. Numbers, however carefully produced, risk obscuring the individual human realities they aggregate — the lives cut short, the works that were never written, the families destroyed. We proceed because we believe that quantitative evidence, when honestly presented alongside its limitations, can complement the archival and testimonial record. We make no causal claims that cannot be substantiated by the data. We acknowledge the significant selection effects inherent in emigration. And we situate our quantitative findings within the documented historical record of Soviet policy toward Ukrainian cultural workers, rather than treating the numbers as speaking for themselves.

---

## 2. Prior Study and Present Expansion

### 2.1 Prior Study (V1, n=415)

A prior version of this study (V1, 2025) examined a sample of 415 Ukrainian creative workers drawn from the ESU, classified manually into migrated and non-migrated groups. That study found a gap of approximately 9 years (migrants 72 yrs vs non-migrants 63 yrs). The V1 analysis applied a pre-1991 death cutoff — excluding all workers who died after the dissolution of the Soviet Union — which systematically removed the longest-lived non-migrants and inflated the gap. The V1 sample was also not systematically sampled and leaned heavily toward writers from the Executed Renaissance cohort — precisely the group most likely to have been killed young in the non-migrated category.

### 2.2 Present Study (V3.0, n=8,585)

The present study uses a complete scrape of the ESU — all 16,215 entries in the database as of early 2026 — combined with AI-assisted classification via the Claude API (Anthropic). Classification was performed using a structured two-step protocol that checks for forced displacement signals first (to correctly identify deportees and internal transfers), then assigns migration status. The full ESU scrape covers writers, visual artists, musicians, theatre figures, architects, photographers, and other creative professionals across the full Soviet period. It is not a curated sample.

V3.0 incorporates a systematic database quality pipeline documented in full in `SCIENTIFIC_METHODOLOGY.md` and `AI_METHODOLOGY_LOG.md`.

### 2.3 Key Differences Between V1 and V3.0

| Feature | V1 | V3.0 |
|---|---|---|
| Sample size (analysable) | 415 | 8,585 |
| Sampling | Manual, unsystematic | Complete ESU scrape |
| Classification | ChatGPT-assisted, manually verified | AI-assisted (Claude API) + validation |
| Groups | 2 (migrated / non-migrated) | 4 (+internal transfer + deported) |
| Validated error rate | Not assessed | 3.2% (n=200 reviewed; complete) |
| Primary gap | +9.0 yrs (with pre-1991 cutoff) | +3.98 yrs (no cutoff) |
| Cox PH | Not performed | HR=0.777 [0.730, 0.828] |
| PSM | Not performed | +3.43 yrs [2.38, 4.51] |

The gap narrowing from V1 (+9.0 yrs) to V3.0 (+3.98 yrs) is expected, not a weakness. V1's pre-1991 death cutoff excluded long-lived non-migrants who survived into Ukrainian independence, artificially depressing the non-migrant mean. V1's small size and non-systematic sampling also over-represented the most extreme cases. The present estimate is more conservative and more defensible precisely because it includes all post-Soviet deaths and covers the full ESU population with a validated error rate.

**Figure 3** shows the V1 vs V3 comparison.

---

## 3. Data and Methods

### 3.1 Data Source

The Encyclopedia of Modern Ukraine (ESU; *Енциклопедія Сучасної України*, esu.com.ua) is the principal biographical reference for modern Ukrainian cultural and intellectual history, published under the auspices of the National Academy of Sciences of Ukraine. As of 2026 it covers approximately 70,000 entries spanning the 19th and 20th centuries, with particular depth in creative professions. Entries typically include birth date, birth location, death date (where applicable), death location, profession, and a biographical summary of several hundred to several thousand words.

A complete scrape of the ESU was performed in late 2025 (17,527 entries retrieved; 16,215 retained after deduplication and encoding normalisation). For the primary analysis, we restrict attention to individuals with documented birth and death years.[^3]

### 3.2 Inclusion and Exclusion Criteria

**Included:** Any individual with (a) a recognised Ukrainian connection (birth, primary activity, or formative career in territory that became the Ukrainian SSR), (b) a creative profession (broadly defined: writer, poet, visual artist, musician, composer, theatre practitioner, filmmaker, architect, photographer, cultural organiser),[^1] (c) birth year ≥ 1840, and (d) documented death during or after the Soviet period (death year ≥ 1921).

**Excluded:**
- *Excluded pre-Soviet* (n=490): Died before 1921 — outside the Soviet-period study scope.
- *Excluded Galicia pre-annexation* (n=91): Active in Galicia before 1939 Soviet annexation; Galician institutions operated under Polish/Austro-Hungarian administration during most of these individuals' active careers. Soviet demographic conditions did not apply.
- *Excluded non-Ukrainian* (n=23): Confirmed non-Ukrainians with no substantive Ukrainian connection (e.g., Gabriela Mistral, Joseph Conrad, Charles Martin Loeffler — figures included in the ESU for comparative biographical entries).
- *Excluded bad dates* (n=74): Conflicting or irreconcilable birth/death year records.
- *Still alive* (n=6,680): No death year recorded — treated as right-censored in the Cox supplementary analysis but excluded from the primary mean-age-at-death comparison.
- *Unknown* (n=61): Insufficient biographical information to classify migration status despite full bio review.
- *Missing dates* (n=206): Migration status assigned but birth or death year not documented in ESU entry.
- *Excluded duplicate* (n=4): Exact duplicate ESU entries (same name, birth year, death year).
- *Excluded non-person* (n=1): ESU entry for an artwork or film title, not an individual.

The CONSORT-style exclusion flowchart is shown in **Figure 4**.

### 3.3 Migration Classification Protocol

Each entry was classified by the Claude API using a two-step protocol:

**Step 1 — Check for forced displacement first.** The classifier checks for explicit signals of deportation (NKVD arrest/exile, labour camp, special settlement order), internal transfer (relocation within USSR under administrative or career pressure, without exit from Soviet jurisdiction), or wartime displacement, before assigning a migration status.

**Step 2 — Assign status.** The classifier assigns one of: *migrated* (left Soviet-controlled territory[^2], ended life outside USSR/post-Soviet states), *non_migrated* (entire life and death within Ukrainian SSR or adjacent Soviet territory), *internal_transfer* (moved within USSR, did not exit Soviet control), *deported* (explicitly deported or arrested and exiled by Soviet security services), *unknown* (insufficient information after full bio review).

Full classification prompts and model version history are documented in `AI_METHODOLOGY_LOG.md`.

### 3.4 Nationality Determination

Entries were flagged for non-Ukrainian review if their biographical text contained signals of non-Ukrainian national identity. A secondary Claude review confirmed or denied the flag. Confirmed non-Ukrainians were excluded from all analysis groups. Zero entries in the four analysis groups carry a confirmed non-Ukrainian flag in V3.0.

### 3.5 Outcome Variable

The primary outcome is **age at death** (death_year − birth_year). This is a simplification (ignores month/day) but standard in historical demography when exact dates are unavailable. All four analysis groups are restricted to deceased individuals with both birth and death years documented.

### 3.6 AI Classification Validation

A stratified random validation sample of 200 entries was drawn (100 from INCLUDE groups, 100 from EXCLUDE categories). All 200 entries were reviewed against full ESU biographical texts, completing the validation in V3.0. The observed error rate is **3.2%** — approximately 3 classification errors per 100 entries, primarily near-boundary cases where emigration details were sparse or the person lived in Galicia with ambiguous Soviet-era status.

### 3.7 Statistical Methods

**Descriptive statistics:** Mean, median, standard deviation, 95% CI (t-distribution) per group.

**Non-parametric tests:** Mann-Whitney U (two-sided) for pairwise comparisons, robust to non-normality.

**Effect sizes:** Cohen's d (pooled-variance standardised mean difference — values of 0.2, 0.5, and 0.8 correspond to small, medium, and large effects respectively); Cliff's δ (non-parametric ordinal effect size, range −1 to +1).

**Regression:** OLS with age at death as dependent variable. Model 1: migration status only. Model 2: adds birth decade, profession category, and birth region.

**Propensity Score Matching (PSM):** Nearest-neighbour matching on estimated propensity to migrate (logistic model, covariates: birth decade, profession, birth region). 1:1 matching; gap estimated from matched sample. Bootstrap CI (2,000 resamples).

**Cox Proportional Hazards:** Complete-case model (n=8,585; all event_observed=1). Adjusted model adds birth decade, profession, region. PH assumption tested via Schoenfeld residuals. Right-censored supplementary analysis adds living individuals (n=15,165 total). A hazard ratio (HR) below 1.0 indicates lower mortality risk; above 1.0 indicates higher risk.

**Time-varying landmark Cox (deportees):** Landmark analysis in age bands (20–30, 30–40, … 80–90) to characterise the time-varying hazard profile of the deported group, for whom the global PH assumption is violated.

Full regression tables and alternative model specifications are provided in Appendix B.

---

## 4. Results

### 4.1 Migrants Lived 3.98 Years Longer

The complete ESU scrape yielded 16,215 entries. After applying inclusion/exclusion criteria (see §3.2), 8,585 deceased individuals with complete birth and death year data entered the analysis. Group composition: migrated 1,323 (15.4%), non-migrated 5,957 (69.4%), internal transfer 1,111 (12.9%), deported 194 (2.3%). Gender: 7,191 male (83.8%), 1,358 female (15.8%), 36 unknown (0.4%). Birth years range from 1840 to 1982; the majority were born between 1870 and 1940.

**Figure 1** shows the primary result.

**Table 1: Age at death by migration group**

| Group | n | Mean age at death | Median | SD | 95% CI |
|---|---|---|---|---|---|
| Migrated | 1,323 | 75.43 | 77 | 13.85 | [74.68, 76.17] |
| Non-migrated | 5,957 | 71.45 | 73 | 13.59 | [71.10, 71.79] |
| Internal transfer | 1,111 | 71.09 | 73 | 13.59 | [70.29, 71.89] |
| Deported | 194 | 49.43 | 46 | 15.41 | [47.26, 51.60] |

Migrants lived an average of **3.98 years** longer than non-migrants (Cohen's d=0.292; Cliff's δ=0.18; p<0.001). **Figure 2** shows Kaplan-Meier survival curves; the migrated group separates from non-migrated at approximately age 40 and the gap widens through the main mortality period (ages 50–80).

**Table 2: Pairwise statistical comparisons**

| Comparison | Gap | Cohen's d | p-value |
|---|---|---|---|
| Migrated vs Non-migrated | +3.98 yrs | 0.292 | <0.001 |
| Migrated vs Deported | +26.00 yrs | 1.850 | <0.001 |
| Non-migrated vs Deported | +22.02 yrs | 1.613 | <0.001 |
| Non-migrated vs Internal transfer | +0.36 yrs | 0.026 | 0.267 (NS) |

The migrated vs non-migrated comparison and both comparisons involving the deported group are significant at p<0.001; the two deported comparisons also show very large effect sizes (d>1.6). The internal transfer comparison is the only null result — and by design, the most informative control.

OLS regression confirms the gap survives adjustment for birth cohort, profession, and region: the migrated coefficient falls from +3.98 to +2.72 years (Model 2, R²=0.085, F=61.54, p<0.001; **Figure 10**). Propensity score matching narrows the gap to +3.43 years (bootstrap 95% CI: 2.38–4.51), a 13.8% attenuation — the migrant advantage cannot be explained by measured selection covariates alone.

Cox proportional hazards modelling (**Figure 11**) yields an adjusted HR of 0.777 [0.730, 0.828] for migrants — approximately 22% lower instantaneous mortality risk at any given age. Deported workers show HR=4.403 [3.805, 5.095] — more than four times the mortality hazard. The internal transfer HR (1.09 [1.02, 1.16], p=0.013) is slightly elevated but far smaller than the deported effect; the mean comparison for this group is null. The proportional hazards assumption is violated for all three migration groups (Schoenfeld residual test p<0.001 for all); reported HRs are therefore average effects over the full follow-up period. Time-varying analysis for the deported group, where the violation is most substantively important, is presented in §4.2.

### 4.2 Deported Workers Died 22 Years Earlier

The deported group represents the study's most analytically important finding. Their mean age at death of 49.43 years — a 22.02-year deficit relative to non-migrants (Cohen's d=1.613) — is the direct demographic signature of Soviet political violence.

**Age structure.** The vast majority of deported workers were born between 1880 and 1910, placing them at ages 27–57 during the Great Terror (1934–38) (see Appendix A, Figure A14 for birth year distributions and Figure A2 for the deported age-at-death distribution).

**Death year clustering.** **Figure 5** shows deported workers' deaths clustering sharply in 1937–38. Sixty-six of the 194 deported workers (34.0%) died in 1937 alone — the year of peak Stalinist terror. Their mean age at death in 1937 was 42.7 years. **Figure 6** shows the year-by-year breakdown.

**The 1937 spotlight.** The Sandarmokh executions of 27 October–4 November 1937 (1,111 Solovki prisoners shot, roughly 290 of them Ukrainians; Dmitriev 1999) account for a substantial fraction of the 1937 deaths. Soviet security services executed hundreds of Ukrainian cultural figures in a matter of months during the Great Terror. The ESU captures many of these individuals through archival and memorial records, but — as Section 5.3 documents — many others are absent from the ESU entirely.

**Time-varying hazard.** The PH assumption is violated for the deported group (Schoenfeld residual test p<0.001). Landmark Cox analysis (**Figure 12**) shows peak HR=1.86 at age 40–50 — the Terror-period execution window. By ages 70–80, deportee survivors show mortality hazard indistinguishable from non-migrants (HR=1.19, NS), consistent with survivor selection: those who survived the terror and camp system tended to be unusually resilient.

**Period breakdown for non-migrants.** Table 3 shows non-migrant deaths by historical period:

**Table 3: Non-migrant deaths by period**

| Period | Deaths | Mean age at death | % of total |
|---|---|---|---|
| 1921–1929 (Early Soviet/NEP) | 95 | 58.4 | 1.6% |
| 1930–1933 (Holodomor/Purges) | 54 | 59.5 | 0.9% |
| 1934–1938 (Great Terror) | 96 | 55.8 | 1.6% |
| 1937 only (Terror peak) | 25 | 49.4 | 0.4% |
| 1939–1945 (WWII) | 207 | 55.1 | 3.5% |
| 1946–1953 (Late Stalin) | 124 | 62.6 | 2.1% |
| 1954–1964 (Khrushchev Thaw) | 236 | 66.6 | 4.0% |
| 1965–1991 (Stagnation/Late USSR) | 1,432 | 69.2 | 24.0% |
| Post-1991 | 3,713 | 74.7 | 62.3% |

The dominance of post-1991 deaths (62.3% of non-migrants) reflects the large cohort of Soviet-era workers who survived into Ukrainian independence. The non-migrant mean of 71.45 incorporates these long-lived survivors — meaning the observed gap is not an artefact of a depressed non-migrant mean; the non-migrant mean is itself elevated by post-Soviet longevity.

### 4.3 Moving Within the Soviet System Did Not Help

The internal transfer group — workers who relocated within the USSR but did not exit Soviet jurisdiction — shows no significant mean age at death advantage over non-migrants: +0.36 years, p=0.267 (NS), Cohen's d=0.026. **Figure 7** illustrates this near-zero gap.

This null result is the study's most important control finding, and it directly addresses the most obvious alternative explanation for the migrant advantage: the "healthy migrant" hypothesis — the possibility that people who move are simply healthier, more resourceful, or more privileged than those who stay, regardless of where they move to. If that were the primary driver, internal transfers should also show a survival advantage. They moved comparable distances, navigated comparable institutional barriers, and disrupted their lives comparably. Yet they gained nothing. The survival advantage is not associated with geographic mobility itself — it is specifically associated with exit from Soviet political jurisdiction. This distinction is critical: it shifts the interpretive weight from selection (who chose to leave) toward treatment (what they were leaving behind).

### 4.4 The Gap Holds Across Professions, Cohorts, Genders, and Geography

**Profession.** The migrant advantage is not driven by a single profession. **Figure 8** and Table 4 show the gap across all six profession categories:

**Table 4: Age at death by profession and migration group**

| Profession | Migrated LE | n | Non-mig LE | n | Dep LE | n | Gap (M−NM) |
|---|---|---|---|---|---|---|---|
| Writers/Poets | 74.5 | 389 | 70.5 | 1,753 | 46.0 | 123 | +4.0 |
| Visual Artists | 74.8 | 384 | 71.6 | 1,954 | 56.9 | 39 | +3.2 |
| Musicians/Composers | 75.8 | 308 | 71.5 | 914 | 45.1 | 13 | +4.4 |
| Theatre/Film | 75.5 | 64 | 71.8 | 731 | 55.2 | 9 | +3.7 |
| Architects | 79.0 | 61 | 73.2 | 384 | 61.0 | 4 | +5.8 |
| Other Creative | 77.7 | 117 | 73.3 | 221 | 63.5 | 6 | +4.4 |

Writers/Poets — the group most associated with the Executed Renaissance — show a gap (+4.0 yrs) consistent with the overall finding. The fact that the advantage is present in every category rules out a simple "Writers were targeted more" confounding story. Among deportees, Writers/Poets show the youngest mean age at death (46.0 yrs, n=123), consistent with the literary intelligentsia bearing the brunt of the Great Terror.

**Birth cohort.** **Figure 9** shows mean age at death by birth decade. The gap is largest for the 1880s (+5.0 yrs) and 1890s (+4.7 yrs) cohorts — the Executed Renaissance generation — and smallest for the 1930s cohort (+1.7 yrs), consistent with the post-Stalinist easing of direct violence.

**Table 5: Birth cohort analysis**

| Birth decade | Mig LE | n | NM LE | n | Dep LE | n | Gap (M−NM) |
|---|---|---|---|---|---|---|---|
| 1880s | 74.3 | 176 | 69.3 | 260 | 57.3 | 32 | +5.0 |
| 1890s | 75.5 | 231 | 70.8 | 325 | 44.7 | 61 | +4.7 |
| 1900s | 75.2 | 218 | 72.4 | 650 | 44.2 | 59 | +2.8 |
| 1910s | 77.6 | 219 | 74.9 | 808 | 46.9 | 14 | +2.7 |
| 1920s | 78.9 | 167 | 75.4 | 1,259 | 53.2 | 6 | +3.5 |
| 1930s | 74.9 | 92 | 73.2 | 1,136 | 77.8 | 4 | +1.7 |

**Gender.** Male workers dominate all groups (among workers with known gender, migrants are 79.3% male and deportees 92.6% male; 36 entries across all groups have unknown gender). The migrant survival advantage holds for both genders. Female migrants live notably longer than male migrants (78.1 vs 74.7 yrs). Full gender breakdowns are provided in Appendix A, Figures A7–A8.

**Geography.** Lviv (44.8% migrated) and Ternopil (52.9%) show migration rates three to four times higher than Kyiv (13.9%), consistent with geographic proximity to western borders and Habsburg/Polish emigration networks. The Donetsk 0.0% reflects the complete absence of emigration from this heavily Russified industrial city.

**Temporal structure.** The period analysis (Table 3) reveals two critical patterns. Mean age at death rises monotonically from the Early Soviet period (58.4 yrs) through Post-1991 (74.7 yrs). The dominance of post-1991 deaths (62.3% of all non-migrant deaths) means the 3.98-year gap is conservative. Migrants are more than twice as likely to reach age 90 (15.0% vs 6.3% of non-migrants).

### 4.5 Sensitivity and Robustness

**AI error sensitivity.** **Figure 13** shows the gap as a function of AI error rate. The finding remains positive up to approximately 8% error. Our validated rate (3.2%) is well within the safe margin. At 3.2% error, the sensitivity-adjusted gap is 3.24 years; at 10% error, it remains positive at 1.84 years. Three additional robustness scenarios (duration assumptions, post-Soviet emigrant handling, bootstrap misclassification) are summarised in Appendix B; the finding persists across all specifications.

**Missing-worker bias.** **Figure 14** quantifies the ESU's coverage bias. Seven individuals confirmed to meet study inclusion criteria are absent from the ESU (see §5.3 for names). Their mean age at death is 46.7 years — 25 years below the non-migrant mean. Adding these 7 workers widens the gap to 4.01 years; adding 50 plausible missing workers at a conservative assumed mean of 38 years widens it to 4.26. Under no plausible assumption does adding missing repressed workers *narrow* the gap — the estimate is a conservative lower bound.

**Right-censored supplementary analysis** (N=15,165 including right-censored living individuals): Migrated HR=1.346 (95% CI: 1.262–1.434). The reversal relative to the complete-case model reflects the censoring imbalance: ~52% of non-migrants are right-censored while essentially all migrants are deceased. The complete-case model (HR=0.777) is the primary result. Censoring patterns are documented in Appendix A, Figures A11–A12.

---

## 5. Discussion

### 5.1 What These Patterns Establish

The convergence of evidence presented in Section 4 points to a primary conclusion: **Soviet conditions — particularly state-organised violence and its secondary effects — shortened the lives of the Ukrainian creative workers who remained under Soviet control.** The evidence for this interpretation rests on three pillars, each of which independently constrains alternative explanations.

**First, the deportee deficit is a direct violence signature.** The 22.02-year gap between non-migrants and deportees (Cohen's d=1.613) is not a statistical inference about systemic disadvantage — it is the demographic imprint of state-organised killing. The 91 non-migrated and deported deaths concentrated in 1937 alone (average age ~44.5), the near-total destruction of the 1890s deported cohort (mean age at death 44.7 years), and the time-varying Cox analysis showing peak hazard at ages 40–50 — the exact window when Terror-era deportees were in their prime — all point to excess mortality from direct state violence that had no equivalent in migrant communities. This is not a contested inference; it is the ESU's quantitative capture of historically documented events.

**Second, the internal transfer null result rules out selection as the dominant explanation.** If the 3.98-year migrant advantage were primarily driven by selection effects — healthier, wealthier, or more resourceful people choosing to leave — we would expect any form of geographic mobility to confer some advantage. It does not. Internal transfers gained nothing (+0.36 yrs, p=0.267). They navigated comparable institutional barriers, relocated comparable distances, and disrupted their lives comparably — yet their mortality is indistinguishable from non-migrants. The advantage is specific to exiting Soviet jurisdiction.

**Third, the gap's cohort structure matches the historical timing of repression.** The birth cohort analysis (Table 5) shows the gap is largest for the 1880s (+5.0 yrs) and 1890s (+4.7 yrs) cohorts — the Executed Renaissance generation, at peak vulnerability during the Great Terror — and smallest for the 1930s cohort (+1.7 yrs), who came of age after the worst Stalinist violence had ended. If the gap were driven primarily by baseline differences between migrants and non-migrants, we would expect it to be more uniform across cohorts. Instead, it tracks the historical intensity of repression. This pattern, combined with the gap's persistence after regression adjustment (+2.72 yrs) and propensity score matching (+3.43 yrs), and its presence across all six profession categories (Table 4), argues against a simple compositional or selection-driven explanation.

Selection effects are real and acknowledged. Workers who emigrated may have been positively selected for resourcefulness, social capital, and health. This study cannot fully distinguish the selection component from the treatment component; wave-level disaggregation (deferred to future work, see §5.3) would be required. But the internal transfer control, the cohort patterning, and the consistency across subgroups collectively constrain the plausible magnitude of selection effects — they cannot explain the full pattern observed.

### 5.2 Association, Not Causation

We do not claim that emigration *caused* longer life in the sense of a clean experimental treatment. Migration was not random. Workers who emigrated may have differed from those who stayed in ways we cannot fully observe: health at the time of emigration, political connections, language skills, family circumstances, and sheer timing luck (the window for emigration closed for most workers by the mid-1950s). PSM controls for measured covariates; unmeasured confounders remain.

**Galician survival selection.** Workers from Galicia (Western Ukraine, under Polish/Austrian rule until 1939) were geographically positioned to emigrate westward more easily and had pre-existing North American diaspora networks. They also experienced Soviet control later — their exposure to the worst Stalinist terror years was shorter. Some of the observed advantage may reflect this different exposure history rather than emigration per se.

**Healthy migrant effect.** Workers who survived the emigration journey — often under wartime conditions — were already selected for physical resilience. This selection bias would inflate the observed migrant mean age at death.

**Post-Soviet non-migrant composition.** 62.3% of non-migrant deaths occurred after 1991. The non-migrant mean is elevated by a large cohort of workers who lived long into Ukrainian independence. This makes the observed gap conservative: restricting to Soviet-period deaths only would show a larger gap.

Despite these caveats, the consistency of the gap across cohorts, professions, and genders — and its persistence through PSM and OLS adjustment — provides reasonable confidence that the observed association reflects a real mortality differential, partly caused by the genuine survival consequences of exiting Soviet control.

### 5.3 Limitations

**ESU coverage bias.** The ESU disproportionately covers culturally prominent individuals. Workers who were arrested, killed, and whose work was suppressed may have smaller or absent entries. This bias is asymmetric: the most severely repressed workers are most likely to be missing. Current estimates are therefore **conservative lower bounds** on the true mortality differential. Seven confirmed missing individuals illustrate this: Vasyl Stus (died Perm-36, age 47), Mykola Khvylovy (suicide, age 40), Mykola Zerov (shot Sandarmokh, age 47), Les Kurbas (shot Sandarmokh, age 50), Mykola Kulish (shot Sandarmokh, age 45), Oles Dosvitniy (shot, age 43), Mykola Boychuk (shot, age 55). Their mean age at death is 46.7 years. Ages are calculated as death_year minus birth_year, consistent with the study's primary method.

**Classification quality.** The validated AI error rate is 3.2%, based on a complete 200-entry stratified review. Errors were concentrated in near-boundary Galician cases. The sensitivity analysis confirms the finding holds robustly to approximately 8% error.

**Observational design.** This is an observational study. Causal inference is limited by self-selection into migration, unmeasured confounders, and the impossibility of a counterfactual. PSM partially addresses measured confounders; unmeasured ones cannot be controlled with available data.

**Post-Soviet composition.** 62.3% of non-migrant deaths occurred after 1991. The gap captures lifetime exposure — not purely Soviet-period exposure. This is appropriate for a lifespan study but means the gap cannot be read as reflecting Soviet-period mortality differentials alone.

**Galician survival selection.** Workers from Galicia had earlier and easier access to emigration routes and experienced Soviet rule only from 1939. Their inclusion in the "migrated" category means some of the observed advantage may reflect different exposure history rather than emigration per se. Galicia pre-annexation entries are excluded from the analysis (see §3.2), but Galicians who remained in the Soviet system post-1939 are included.

**Wave disaggregation deferred.** An early analysis (Stage 9) attempted to disaggregate migrants by emigration wave (pre-1922, 1939–45, 1946–91). The classifier proved unreliable: it recovered birth and death years from biographical text rather than actual emigration dates, leading to spurious wave assignments. This analysis was retracted. Wave disaggregation is the primary data collection priority for the next version.

**Living cohort assumptions.** The right-censored supplementary Cox analysis treats living individuals as censored at 2026. This introduces bias because living individuals are concentrated in the non-migrated group (~52% censored). The complete-case Cox (HR=0.777) is the primary model.

### 5.4 Historical Interpretation and Prior Research

The 1880–1910 birth cohorts show the largest migrant/non-migrant gaps (+5.0 yrs for the 1880s, +4.7 yrs for the 1890s). These individuals were in their 30s and 40s — peak productive and politically vulnerable ages — during the Great Terror (1937–38) and the wartime period (1941–45). For these cohorts, the decision or opportunity to emigrate was, in many documented cases, literally life or death.

The 1937 death concentration among deportees (66 of 194 died in 1937, mean age 42.7; deported workers dying in the 1934–38 period had a mean age of just 43.5 years; those in 1939–45 died at mean 45.0 years) reflects the Sandarmokh massacres and the broader Great Terror, when Soviet security services executed hundreds of Ukrainian cultural figures within months — roughly 290 Ukrainians at Sandarmokh alone in a single week (Dmitriev 1999). This is not a statistical artefact — it is the ESU's partial capture of a historically documented event.

The late-cohort analysis also reveals convergence: workers born in the 1930s show a much smaller gap (+1.7 yrs), consistent with the post-Stalinist easing of direct violence against intellectuals. The conditions producing the large mortality differential were specific to the Stalinist period.

The reduction in the measured gap from V1 (+9.0 yrs) to V3.0 (+3.98 yrs) does not represent a finding that Soviet repression was less lethal than previously estimated. The narrowing is driven by two methodological changes: V1's pre-1991 death cutoff and non-systematic sampling. The V3.0 estimate is more conservative and more defensible.

Our findings are broadly consistent with existing historical scholarship on Soviet repression. Studies of Gulag mortality document catastrophic death rates in Soviet labour camps, reaching 20–25% annually during 1942–1943. Comparative demography of Soviet versus Western European general populations documents a Soviet mortality penalty that grew from approximately 3 years in the mid-1960s to over 10 years by the early 1990s. Our finding of a 3.98-year migrant advantage is consistent with the lower end of this range, though our dataset captures both the general Soviet mortality penalty and the profession-specific repression effect.

**Figure 15** shows annual death rates for each group, normalised by group size, and **Figure 16** gives a simplified three-line view of the same measure. Together they show when, in calendar time, each group's deaths occurred: the 1937 Terror peak, the WWII surge, and the post-1991 concentration of non-migrant deaths. Comparisons against Ukrainian SSR and other Soviet general-population life expectancy estimates (Meslé & Vallin 2004; United Nations 2022) are given in Appendix A, Figures A9–A10.

---

## 6. Conclusion

This study provides the first large-scale quantitative evidence that Soviet cultural repression had measurable demographic consequences for Ukrainian creative workers as a professional class. The primary gap of **3.98 years** (75.43 yrs vs 71.45 yrs; Cohen's d=0.292; p<0.001) is verified against the full 8,585-entry dataset, persists after controlling for birth cohort, profession, and region, and is robust to classification error rates well above the validated 3.2%.

Three findings, taken together, constrain the interpretation. First, the **22.02-year deportee deficit** (mean age 49.43 yrs; Cohen's d=1.613) is not a statistical inference — it is the direct mortality signature of state-organised violence, concentrated in 1937 (66 of 194 deported workers died that year, at mean age 42.7). Second, the **internal transfer null result** (+0.36 yrs, p=0.267) demonstrates that the migrant advantage is specific to exit from Soviet jurisdiction, not geographic mobility per se — ruling out the "healthy migrant" hypothesis as the primary explanation. Third, the **cohort concentration** of the gap in the 1880s–1890s birth cohorts (the Executed Renaissance generation) and its near-disappearance for post-Stalinist births matches the historical timeline of repression, not a timeless selection effect.

The current dataset provides a conservative lower bound. The ESU's coverage bias systematically excludes the most severely repressed workers — the very individuals whose absence would widen, not narrow, the observed gap. Adding the 7 confirmed missing workers (mean age 46.7) widens it to ~4.0 years; adding 50 plausible missing workers widens it further.

These findings complement what Ukrainian historians have documented through archival and testimonial evidence: that Soviet cultural policy was associated with substantial mortality differentials among the creative workers who remained under Soviet rule. The numbers do not tell the full story — they cannot capture the individual lives, the works that were never written, the music that was never composed, the theatres that went dark — but they provide a quantitative dimension to the historical record that has not previously existed at this scale.

We make no claim that this analysis is definitive. The selection effects inherent in emigration preclude clean causal inference, and the ESU is not a complete census. Future research should seek to replicate these findings using alternative data sources — particularly Soviet-era repression records, diaspora archives, and memorial databases — and should apply methods capable of addressing the selection problem more rigorously. Priorities include: (1) collecting explicit emigration dates for wave disaggregation; (2) extending to non-creative professional categories; (3) estimating the characteristics of ESU-absent repressed workers; (4) independent replication using the VIVO biographical database.

**The Executed Renaissance is not merely a literary metaphor — it describes a historical demographic event whose mortality signature, this study demonstrates, is quantitatively detectable at scale among the documented figures of Ukrainian cultural life.**

---

## 7. Figure Index

**Figure 1** — *Primary mean age at death comparison.* Bar chart showing mean age at death (±1 standard error) for all four migration groups. The central result is immediately visible: migrants (75.43 yrs) outlived non-migrants (71.45 yrs) by 3.98 years, while deportees (49.43 yrs) died 22.02 years earlier than non-migrants. Internal transfers (71.09 yrs) are statistically indistinguishable from non-migrants. Error bars show ±1 standard error; 95% confidence intervals are given in Table 1 and do not overlap for migrants and non-migrants.

**Figure 2** — *Kaplan-Meier survival curves.* Survival probability as a function of age for all four groups. The migrated and non-migrated curves track closely until approximately age 40, then diverge progressively through ages 50–80 — the primary mortality period. The deported curve drops sharply from age 35, reflecting concentrated state violence during the Terror and WWII years. Reference lines mark the non-migrated median (73 yrs) and deported median (46 yrs).

**Figure 3** — *V1 vs V3.0 comparison.* Side-by-side comparison using consistent two-group framing (left USSR vs stayed in Soviet sphere) to enable direct comparison between V1 (n=415, gap=+9.0 yrs) and V3.0 (n=8,585, gap=+4.6 yrs in two-group framing). The gap narrowed because V1's pre-1991 death cutoff excluded long-lived non-migrants who survived into Ukrainian independence, and V1's non-systematic sampling over-represented the most extreme cases. The narrower V3.0 estimate is more conservative and more defensible.

**Figure 4** — *CONSORT exclusion flowchart.* Complete documentation of the exclusion pipeline from 16,215 scraped ESU entries to 8,585 analysable individuals, showing every exclusion category and count. Ensures full transparency about how the analysable cohort was derived and where potential selection effects enter the data.

**Figure 5** — *Deported death year distribution.* Histogram of death years for the deported group (n=194), showing the extreme concentration in 1937: 66 of 194 deported workers (34.0%) died in a single year during the Great Terror. This is the ESU's partial demographic capture of the Sandarmokh massacres and the broader campaign of mass execution of Ukrainian cultural figures.

**Figure 6** — *Deported deaths by year, 1921–1965.* Year-by-year count of deported worker deaths, isolating the chronological structure of state violence. The 1937 peak is followed by elevated mortality through 1938–1945 (late Terror + WWII camp deaths), then a sharp decline as the surviving deportees age out of the highest-risk period.

**Figure 7** — *Internal transfer null result.* Direct comparison of internal transfer (71.09 yrs) and non-migrated (71.45 yrs) groups, showing a gap of just +0.36 years (p=0.267, not significant). This is the study's most important control finding: geographic movement within the Soviet system conferred no survival advantage. Only exit from Soviet jurisdiction is associated with longer life.

**Figure 8** — *Mean age at death by profession and migration group.* Grouped bar chart showing the migrant advantage across all six profession categories (Writers/Poets, Visual Artists, Musicians/Composers, Theatre/Film, Architects, Other Creative). The gap is present in every category, ranging from +3.2 years (Visual Artists) to +5.8 years (Architects), ruling out the possibility that the overall finding is driven by a single profession.

**Figure 9** — *Birth cohort mean age at death.* Mean age at death by birth decade for migrants and non-migrants. The gap is largest for the 1880s (+5.0 yrs) and 1890s (+4.7 yrs) cohorts — the Executed Renaissance generation, who were at peak creative and politically vulnerable ages during the Great Terror — and smallest for the 1930s cohort (+1.7 yrs), consistent with the post-Stalinist easing of direct violence.

**Figure 10** — *OLS regression coefficient plot.* Forest plot of regression coefficients from Model 2 (adjusted for birth decade, profession, and region). The migrated coefficient falls from +3.98 (unadjusted) to +2.72 (adjusted), showing that approximately 1.26 years of the raw gap is explained by observable selection covariates. The residual 2.72-year adjusted gap remains highly significant (p<0.001).

**Figure 11** — *Cox proportional hazards forest plot.* Hazard ratios and 95% CIs from the adjusted Cox model (controlling for birth decade, profession, region). Migrants: HR=0.777 [0.730, 0.828] — approximately 22% lower instantaneous mortality risk at any given age. Deported: HR=4.40 [3.81, 5.10] — more than four times the mortality hazard. Internal transfers: HR=1.09 [1.02, 1.16] — slightly elevated, but far smaller than the deported effect.

**Figure 12** — *Deported hazard ratio by age band.* Time-varying (landmark) Cox analysis decomposing the deported group's overall HR into age-band-specific estimates. Peak HR=1.86 occurs at age 40–50 — the Terror-period execution window, when most deportees were in their prime years. By ages 70–80, deportee survivors show mortality indistinguishable from non-migrants (HR=1.19, NS), consistent with survivor selection: those who survived the camps and executions were unusually resilient.

**Figure 13** — *Sensitivity to AI classification error.* The mean age at death gap plotted as a function of assumed AI error rate (0–20%). At the validated error rate of 3.2%, the gap is 3.24 years. The finding remains positive up to approximately 8% error — well above the validated rate. Even at 10% error (more than three times the measured rate), the gap remains positive at 1.84 years.

**Figure 14** — *Missing-worker sensitivity.* Estimated gap as a function of the number of missing repressed workers (M) and their assumed mean age at death. The 7 confirmed ESU-absent workers (mean age 46.7 yrs) widen the gap to 4.01 years; adding 50 plausible missing workers at a conservative assumed mean of 38 years widens it to 4.26. Under no plausible (M, age) combination does the gap narrow — the current estimate is a conservative lower bound.

**Figure 15** — *Annual death rates by migration group, 1921–1992.* Each line shows deaths per year as a percentage of that group's total size, normalising for the large differences in group size (non-migrated n=5,957 vs deported n=194). The deported line dominates the chart: 34.0% of the entire deported cohort died in 1937 alone, with a second, smaller peak during WWII (1942). Annual rates for the other three groups stay below about 3.5% throughout.

**Figure 16** — *Annual death rates, simplified three-line view.* The same measure as Figure 15, with non-migrated and deported workers combined into a single "stayed in Soviet sphere" line (n=6,151) so that the scale is readable. Three features are visible: (1) the 1937 Terror peak in the combined line; (2) the WWII-era surge, sharpest among internal transfers in 1942; (3) through most of the late Soviet period the non-migrant annual rate sits *below* the migrant rate, because 62.3% of non-migrant deaths occurred after 1991. These are shares of each group dying in a given year, not age-specific mortality risks, so this chart shows the timing of deaths rather than relative risk.

Additional figures (box plots, violin plots, gender breakdowns, geographic detail, birth year distributions, Soviet republic comparisons, educated-urban baseline, censoring patterns, multi-scenario sensitivity summaries, and a plain-language view of the deported hazard by age) are provided in **Appendix A**.

---

## 8. AI Methodology Note

Classification of 16,215 entries was performed using the Anthropic Claude API across multiple stages:

- **Primary classification (Stage 4):** claude-sonnet-4-6 with structured two-step protocol (check forced displacement first; then assign migration status). Rate: 2 requests/second to ESU scraping; 0.5 requests/second to Claude API.
- **Stage 12 B3 reclassification:** claude-haiku-4-5-20251001 for 57 API-error retries.
- **Stage 14 reclassification:** claude-haiku-4-5-20251001 for 135 authentication-error retries.
- **Nationality review (Stage 6+):** Secondary Claude review for entries flagged as potentially non-Ukrainian.

**Validation (complete, V3.0):**
A stratified random validation sample of 200 entries (100 INCLUDE, 100 EXCLUDE categories) was drawn and reviewed in full against ESU biographical texts. The complete review is documented in `validation/validation_v2_6_sample.csv` and `validation/validation_v2_6_reviewer.html` (200-entry main review) and `validation/stage14_reviewer.html` (Stage 14 135-entry review). Final observed error rate: **3.2%**. Six corrections identified in the Stage 14 validation review were applied as Stage 15 patches.

**V3.0 database corrections summary:**
- Stage 12 B1: 8 hardcoded patches for validation-identified errors
- Stage 12 B2: 97 birth-year-as-death-year corrections
- Stage 12 B3: 57 API-error classification retries
- Stage 12 B4: Non-Ukrainian audit (0 corrections required in analysis groups)
- Stage 13: 8 validation-review corrections
- Stage 14: 135 API-authentication-error reclassifications
- Stage 15: 6 Stage-14-review corrections

Full classification prompts, model versions, and per-entry reasoning are stored in the `migration_reasoning` column of `esu_creative_workers_v2_6.csv`. Methodology documentation: `AI_METHODOLOGY_LOG.md`. All scripts: `ukraine_v2/` directory.

---

[^1]: The full list of Ukrainian-language profession keywords used for filtering is documented in `SCIENTIFIC_METHODOLOGY.md`, Section 5.

[^2]: "Soviet-controlled territory" includes the Ukrainian SSR, other Soviet republics, and Soviet-occupied territories. Workers who emigrated to any non-Soviet destination (Western Europe, North America, Australia, etc.) are classified as migrated.

[^3]: Individuals without documented death years (n=6,680) are treated as right-censored in the supplementary Cox analysis but excluded from the primary mean-age-at-death comparison.

---

## 9. Bibliography

Andreev, E. M., Darsky, L. E., & Kharkova, T. L. (1998). Demographic History of Russia, 1927–1959. *Informatika*.

Applebaum, A. (2003). *Gulag: A History*. Doubleday.

Conquest, R. (1968). *The Great Terror: Stalin's Purge of the Thirties*. Macmillan.

Dmitriev, Yu. A. (1999). *Mesto rasstrela Sandarmokh* [Sandarmokh, the Place of Execution]. Petrozavodsk.

Grabowicz, G. G. (1981). *Toward a History of Ukrainian Literature*. Harvard Ukrainian Research Institute.

Meslé, F., & Vallin, J. (2004). Mortality in Eastern Europe and the Former Soviet Union: Long-term trends and recent upturns. *Demographic Research*, Special Collection 2, 45–70.

Shkandrij, M. (1992). *Modernists, Marxists and the Nation: The Ukrainian Literary Discussion of the 1920s*. Canadian Institute of Ukrainian Studies Press.

Snyder, T. (2010). *Bloodlands: Europe Between Hitler and Stalin*. Basic Books.

United Nations Population Division. (2022). *World Population Prospects 2022 Revision*. United Nations.

---

## Appendix A: Supplementary Figures

**Figure A1** — *Box plots by group.* Interquartile range, median, and outlier distribution for all four groups. The migrated and non-migrated distributions overlap substantially but differ in central location. The deported distribution is dramatically compressed downward, with a median of 46 and multiple outliers above 70 — the survivors.

**Figure A2** — *Deported group age at death distribution.* Histogram of age at death for the 194 deported workers (mean 49.4 years, median 46). Most deaths fall between ages 30 and 55 — the Terror and Gulag years — with a smaller tail of survivors who reached their 60s to 90s.

**Figure A3** — *Split violin plots by group and gender.* Full distribution of age at death for each migration group, split into men (left) and women (right), with quartile lines. In every group women's distribution sits higher than men's. The deported distributions sit far below the other three groups for both sexes (the female deported half rests on only 14 individuals).

**Figure A4** — *Death year histogram (migrated vs non-migrated).* Temporal distribution of deaths across the 20th century. Non-migrant deaths are concentrated in the post-1960 period (62.3% after 1991), while migrant deaths are more evenly distributed. The different temporal profiles reflect different exposure histories to Soviet conditions.

**Figure A5** — *Non-migrant deaths by Soviet historical period.* Mean age at death for non-migrants by period: Early Soviet/NEP (58.4 yrs), Holodomor (59.5), Great Terror (55.8), WWII (55.1), Late Stalin (62.6), Thaw (66.6), Stagnation (69.2), Post-1991 (74.7). The monotonic increase after the Terror reflects both improving conditions and cohort ageing effects.

**Figure A6** — *Geographic migration rates by city of birth.* Migration rates for the top 20 birth cities, illustrating the west-to-east gradient: Lviv (44.8%), Ternopil (52.9%), and Chernivtsi (34.8%) reflect Galician/Bukovinian emigration networks, while eastern cities show rates near zero. Kyiv (13.9%) occupies a middle position.

**Figure A7** — *Gender composition by group.* Male workers dominate all groups: migrants 79.3% male, non-migrants 84.6%, internal transfers 85.5%, deported 92.6% (percentages among workers with known gender). The deported group's heavily male composition reflects the Soviet security services' documented pattern of targeting male cultural figures.

**Figure A8** — *Mean age at death by gender and migration group.* The migrant survival advantage holds for both sexes. Female migrants live notably longer than male migrants (78.1 vs 74.7 yrs), consistent with the general female longevity advantage. The gap between migrant and non-migrant women (+4.3 yrs) is comparable to the gap for men (+3.7 yrs).

**Figure A9** — *Soviet republic comparisons.* ESU creative worker estimates compared to published period life expectancy data (Meslé & Vallin 2004; United Nations 2022) for Ukrainian SSR, Russian SFSR, Baltic, and Central Asian Soviet republics. Provides cross-republic contextualisation showing where creative workers sit relative to general population benchmarks.

**Figure A10** — *Educated-urban baseline comparison.* Non-migrant creative workers compared against an estimated educated-urban Ukrainian population baseline. During repression periods, non-migrant creative workers fall below even the general educated-urban estimate — suggesting profession-specific excess mortality beyond what socioeconomic class alone would predict.

**Figure A11** — *Censoring pattern in right-censored analysis.* Stacked bar showing the proportion of dead vs right-censored (living) individuals in each migration group. The non-migrated group has ~52% censoring (living individuals assumed non-migrant), creating a structural asymmetry that complicates the supplementary right-censored Cox analysis.

**Figure A12** — *Kaplan-Meier with right-censored data.* KM survival curves from the extended dataset (N=15,165 including living individuals) with tick marks at censoring events. The heavy censoring in the non-migrated group is visible as dense tick marks, illustrating why the complete-case model (HR=0.777) is preferred over the right-censored model.

**Figure A13** — *All-groups mean age at death overlay.* All four groups overlaid in a single box/distribution plot for direct visual comparison of central tendency, spread, and overlap. The deportee distribution is visually separated from the other three groups.

**Figure A14** — *Birth year distribution by group.* Histogram showing birth year composition of each analysis group. The migrated cohort skews slightly earlier (more individuals born 1870–1910), consistent with Wave 1 (pre-1922) emigration demographics. This compositional difference is controlled for in the OLS and PSM analyses.

**Figure A15** — *Two-group conservative comparison.* Restricted analysis combining non-migrated, internal transfer, and deported into a single "stayed in Soviet sphere" group — the most sceptic-resistant framing. The gap narrows slightly relative to the 4-group primary analysis but remains substantial and significant.

**Figure A17** — *Sensitivity analysis summary (Scenarios A–C).* Multi-panel summary of three robustness scenarios: A (varying assumed death age of right-censored living individuals, 70–90 yrs), B (including vs excluding vs reclassifying 62 post-Soviet emigrants), C (bootstrap misclassification at 10% error rate). The migrated HR remains stable across all specifications.

**Figure A18** — *Deported mortality hazard by decade of life (plain-language version).* The landmark Cox estimates from Figure 12, redrawn with plain-language labels and 95% confidence bands: deported workers' hazard relative to non-migrants rises from ages 20–30 to a peak of 1.86 at ages 40–50, then declines, with confidence bands crossing 1.0 by ages 70–80. This non-constant hazard is the proportional-hazards violation (Schoenfeld residual test p<0.001) that motivates the landmark analysis.

---

## Appendix B: Robustness Tables and Model Specifications

Full regression output (OLS Models 1 and 2), Cox model diagnostics, propensity score matching balance statistics, and sensitivity scenario details are available in the following analysis output files:

- `analysis_v2_6.txt` — Complete descriptive statistics and primary analysis
- `results/cox_censored_output.txt` — Right-censored Cox model output
- `results/sensitivity_output.txt` — Full sensitivity analysis results
- `results/sensitivity_results.json` — Sensitivity results (machine-readable)
- `results/timevarying_output.txt` — Time-varying landmark Cox output
- `regression_full_output.txt` — OLS regression full output
- `cox_output.txt` — Complete-case Cox model summary

All analysis scripts are available in the `ukraine_v2/` directory. The primary analysis engine is `generate_analysis.py`. Numeric claims in the paper are verified by `check_paper_numbers.py` (184/184 checks pass in V3.0).

---
