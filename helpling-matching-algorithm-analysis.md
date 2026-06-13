# Helpling — Customer ↔ Maid Matching Algorithm: Analysis & Design Brief

> **Status:** Research compilation for further work. Compiled 2026-06-13.
> **Scope (as agreed):** Migrant Domestic Worker (MDW) live-in placement market — Singapore primary, Hong Kong / Gulf secondary. Starting **cold** (no historical data). Primary metric: **offer-acceptance rate** (target 80–90%), with **successful placement** and **3–6 month retention** as guardrails.
> **Method:** 24 sources fetched across 5 angles → 111 candidate claims → 25 adversarially verified (3-vote, needs 2/3 to confirm) → 20 confirmed, 5 refuted. Evidence-quality caveats are flagged throughout and summarised in §9.

---

## 1. Executive Summary

1. **No incumbent in this market actually runs a matching *algorithm*.** HelperPlace, HelperChoice, and SearchMaid are all **self-service browse-and-filter + direct contact** marketplaces. The employer does the searching, filtering, and shortlisting manually. *(confirmed 3-0)* → **A genuine ranking/matching algorithm is a real differentiator, not table stakes.**

2. **Your 80–90% target only makes sense for the *acceptance* definition we chose** — i.e. "of the shortlists we suggest, what % does the customer engage with / accept." It is **not** realistic as a placement or retention number (those are contaminated by interviews, paperwork, and known high early-termination rates).

3. **The biggest constraint is legal/ethical, not technical.** Singapore agencies have been publicly reprimanded for marketing helpers via **nationality/race stereotypes** *(confirmed 3-0)*. Matching on protected attributes (nationality, race, religion) is both a reputational and emerging-legal risk. The algorithm must be **explainable and defensible** — which favours transparent weighted scoring over opaque ML.

4. **Matching here is fundamentally two-sided.** A match only "works" when **both** the employer accepts the helper **and** the helper accepts the placement *(confirmed 3-0)*. Ranking purely by "will the employer click?" is a known failure mode in two-sided marketplaces *(confirmed 3-0)*.

5. **Cold-start recommendation:** Start with a **hard-constraint filter → weighted soft-scoring → two-sided re-rank** pipeline using *content/attribute* features (no behavioral data needed). Instrument acceptance from day one, then evolve to learning-to-rank / collaborative filtering once you have ~thousands of labelled outcomes.

---

## 2. Competitor Teardown — How the market *actually* matches today

| Platform | Model | Mechanics (verified) | Sensitive attributes exposed? |
|---|---|---|---|
| **HelperPlace** (SG/HK) | Self-service marketplace | Employers **contact helpers directly**; filter-based search; sort by "Last Active." **No algorithmic shortlist or compatibility score.** *(3-0)* | Exposes **nationality, gender, language** as explicit filters *(3-0)* |
| **HelperChoice** | Direct-search / self-service | Employer **retains full control** over search & selection; browse-and-filter *(3-0)* | Filters include sensitive demographics |
| **SearchMaid** | Listing **aggregator** (not an agency) | Filter-based search across listings; no matching layer *(3-0)* | Demographic filters |
| **Traditional SG/HK agencies** | Manual, relationship-based | Human consultant shortlists biodatas; in-person/video interviews | Historically marketed via **nationality stereotypes** — drew MOM advisory/reprimand *(3-0)* |

**Onboarding pattern (industry norm):** structured **biodata** profile (skills, experience, languages, nationality, age, marital status, religion, dietary) + employer interview (often video) before commitment.

> ⚠️ **Refuted / low-confidence:** Several specific claims about HelperPlace's exact filter set and HK-vs-SG behaviour were **killed by adversarial voting** (the page content was ambiguous). Treat the table's *direction* (self-service, no algorithm) as solid; treat the *exact filter lists* as needs-verification before you cite them externally. See §9.

**Strategic implication:** The category's UX is "give the employer a search box." A curated, *ranked, explained* shortlist ("here are your top 5, and here's *why* each fits") is a differentiated product — provided the "why" never reduces to a protected attribute.

---

## 3. Features That Drive a "Yes"

Verified signal, ordered by how defensible *and* predictive they are.

### Tier 1 — Strong, legally safe (build the algorithm on these)
- **Task-specific skill match.** Employers evaluate concrete competencies, and roles have *hard* skill requirements — e.g. **elderly-care roles require specific clinical skills** *(3-0)*. Map customer needs (infant care, elderly care, cooking cuisine, pet care, housekeeping) to demonstrated helper skills.
- **Experience specificity.** "Specificity of experience" (e.g. *previous employer context*, years in a comparable household) is a key evaluated attribute *(3-0)* — far more predictive than raw years.
- **Language concordance.** Beyond English, ~**40% of FDWs could converse** in another relevant language *(2-1, treat as indicative)*. Match on the languages the *household actually uses* (e.g. Mandarin, Cantonese, Malay, Tamil).

### Tier 2 — Useful, operationally important
- **Schedule / availability** (live-in start date, off-days, contract status — finishing vs transfer vs fresh).
- **Budget ↔ salary expectation** alignment.
- **Location / accommodation** fit (room provided, household size).

### Tier 3 — Sensitive (handle per §4, do *not* hard-code as preference weights)
- Nationality, race, religion, dietary, age, marital status. These are *requested* by employers in the wild but are precisely the discrimination-risk attributes.

> ⚠️ **Evidence caveat:** The strongest quantitative health/skill stats come from a **single 2018 SingHealth pilot (n=100)** — directional, not authoritative. Don't present these as population truths.

---

## 4. Regulatory & Ethical Constraints (Singapore-first)

**Hard rules (MOM Work Permit — these become *hard filters*, not preferences):**
- An MDW **may only work for her registered employer at the registered address** *(3-0)* — no deployment elsewhere.
- The **employer is legally responsible for the helper's upkeep and maintenance** *(3-0)* (food, accommodation, medical).
- Standard EA service-agreement and replacement terms apply (FairAgency/MOM EA rules).

**Anti-discrimination — the live wire:**
- Singapore's **Workplace Fairness Act (WFA)** enumerates protected characteristics (nationality, age, race, religion, sex, disability, etc.) *(3-0)*, and is **scoped to the employer–employee relationship** *(3-0)*.
- **Critical nuance (confirmed):** The WFA, as drafted, **excludes domestic workers** and **is not yet in force (~end-2027)**. So today there is *no statutory bar* specific to MDW matching — **but**:
  - SG agencies have already been **publicly reprimanded by MOM** for nationality-stereotype marketing *(3-0)*. Reputational/regulatory risk is **active now**, ahead of the law.
  - Building protected-attribute preference weighting now creates **legal debt** that the WFA direction will eventually penalise.

**Design rule that falls out of this:**
> **Use sensitive attributes only as employer-applied *hard filters they explicitly set* (and log consent), never as algorithmic *soft-score weights* the system invents.** The algorithm's *ranking* must be explainable in terms of skills, experience, language, and availability only. This keeps "why was this helper ranked #1?" defensible.

---

## 5. Algorithm Design (Cold-Start)

A **three-stage pipeline**. Stages 1–2 need zero behavioral data; stage 3 needs only declared helper preferences.

```
Customer request ─▶ [1] HARD FILTERS ─▶ [2] WEIGHTED SOFT SCORE ─▶ [3] TWO-SIDED RE-RANK ─▶ Top-N shortlist
                     (eliminate)          (rank by fit)              (mutual viability)
```

### Stage 1 — Hard constraints (binary include/exclude)
Eliminate anyone who *cannot* fit. Examples: required skill absent (e.g. no elderly-care cert for an elderly-care job), availability/start-date conflict, budget far below salary floor, work-permit ineligibility, employer-set explicit must-haves. Output: a *candidate pool*.

### Stage 2 — Weighted soft score (the core ranker)
For each surviving candidate, compute a fit score:

```
Score(helper, customer) = Σ  wᵢ · sᵢ(helper, customer)
```

where each `sᵢ ∈ [0,1]` is a per-feature compatibility sub-score and `wᵢ` is its weight.

**Suggested initial features & weights (cold-start priors — *to be tuned*, see §6):**

| Feature `i` | Sub-score `sᵢ` definition | Initial weight `wᵢ` |
|---|---|---|
| Skill coverage | fraction of customer's needed skills the helper demonstrably has | **0.30** |
| Experience specificity | similarity of past household/role to this one | **0.20** |
| Language concordance | overlap of household languages with helper's | **0.15** |
| Availability fit | start-date & schedule alignment | **0.15** |
| Budget alignment | closeness of salary expectation to budget | **0.10** |
| Logistics fit | accommodation/location/household-size | **0.10** |

> Weights sum to 1.0. **These are priors, not truth** — the whole point of §6 is to learn them from acceptance data.

**Two design choices to decide explicitly:**
- **Penalty vs. partial credit** for missing non-critical skills (recommend graded partial credit so good all-rounders aren't over-penalised).
- **Normalisation** so no single feature with a wide raw range dominates.

### Stage 3 — Two-sided re-rank (don't skip this)
A match needs **both** parties to say yes *(confirmed 3-0)*, and ranking only by employer-click probability is a documented two-sided-marketplace failure *(3-0)*. Combine both directions:

```
MatchScore = f( Score(helper→customer fit) , Score(customer→helper fit) )
```

A simple, robust `f` is the **harmonic mean** (or `min`) of the two sides — it punishes one-sided matches (great for the employer, unattractive to the helper) that would otherwise top a one-sided ranker. Helper-side inputs: declared salary/role/family-type/location preferences, contract-type willingness.

> **Cold-start tip (verified pattern):** Until you have behavioral data, lean on **content/attribute similarity** and **pre-trained text embeddings** for free-text fields (job descriptions, helper self-descriptions, past-role notes) to compute `sᵢ` for "experience specificity" and "skill coverage" semantically rather than by exact keyword match.

---

## 6. Defining & Measuring the 80–90% Target

**Two-sided marketplaces use distinct matchmaking models, and "match rate" is a recognised core metric** *(both 3-0)* — but you must pin the numerator/denominator:

**Primary metric — Offer-Acceptance Rate (what we're targeting):**
```
Acceptance Rate = (shortlists where customer engages/accepts a suggested helper) / (shortlists shown)
```
- Decide "accept" precisely: shortlist-click? interview-request? shortlist-save? **Recommend: "requested interview with ≥1 suggested helper"** as the v1 acceptance event — strong intent, early in funnel, fully attributable to the ranker.

**Guardrail metrics (catch a ranker that games acceptance):**
- **Placement rate** = requests → completed hire/contract. (Slower, contaminated by paperwork.)
- **3–6 month retention** = placements that survive probation (inverse of early-termination/transfer rate — a known industry pain point).

> ⚠️ **Reality check on "80–90%":** Plausible for *interview-request acceptance* with a good ranker. **Not** plausible for placement or retention — frame the 80–90% explicitly as the *acceptance* number and set separate, lower, honest targets for the guardrails.

**Open question to resolve before committing to 80–90%:** *What is the baseline acceptance rate of today's browse-and-filter experience?* Without it, you can't tell if 80–90% is a stretch or a gimme. (Flagged as a top open question by the research.)

---

## 7. Recommended MVP & Evolution Path

**Phase 0 — Instrument first (week 0).** Before any cleverness, log every suggestion shown and every acceptance event. *No data = no path to ML.* This is the single highest-leverage step for a cold-start startup.

**Phase 1 — Rules + weighted score (MVP).** Implement §5 Stages 1–2 with the prior weights. Hand-tune with 3–5 domain experts (experienced placement consultants) rating sample shortlists. Ship the *explained* shortlist UX ("top 5, here's why").

**Phase 2 — Add two-sided re-rank (§5 Stage 3)** once helper-preference data is captured at onboarding.

**Phase 3 — Learn the weights.** After ~hundreds–thousands of logged acceptance outcomes, fit a simple model (logistic regression / gradient-boosted trees) to *learn* `wᵢ` from real acceptance. Keep it interpretable for §4 defensibility.

**Phase 4 — Learning-to-rank / collaborative filtering.** With rich outcome history, move to LTR (e.g. pairwise/listwise ranking) and CF for the "employers like you also accepted…" signal. Retain the hard-filter and explainability layers on top.

---

## 8. Top Risks & Open Questions

**Open questions (must answer to de-risk the target):**
1. **Baseline acceptance** of the current browse-and-filter funnel — needed to calibrate 80–90%.
2. **HK / Gulf constraints** — evidence here is **Singapore-only**; HK and Gulf work-permit and discrimination regimes differ and were not verified.
3. **Helper-preference data** — do you capture enough at onboarding to power the §5 Stage-3 two-sided score?

**Risks:**
- **Discrimination/reputational** — protected-attribute weighting (see §4). Mitigation: filter-only, never weight; consent-log; audit rankings.
- **Cold-start cold-shoulder** — too-small candidate pool makes hard filters return empty shortlists. Mitigation: graded soft constraints + "closest matches" fallback.
- **Optimising the wrong "yes"** — acceptance without placement/retention. Mitigation: guardrail metrics from day one.
- **Evidence thinness** — key skill stats are a single n=100 pilot; don't over-fit priors to them.

---

## 9. Source & Evidence Quality

**Confirmed (≥2/3 adversarial votes):** competitor self-service model; HelperPlace direct-contact + nationality/gender/language filters; HelperChoice employer-controlled search; SearchMaid = aggregator; elderly-care clinical-skill requirement; experience-specificity as key attribute; MDW registered-employer-only rule; employer-upkeep responsibility; two-sided mutual-agreement requirement; one-sided-ranking failure mode; "match rate" as core metric; three matchmaking models; WFA protected traits & employer-employee scope; SG agency nationality-stereotype reprimand.

**Refuted / killed (do NOT rely on):** specific HelperPlace HK matching mechanics (0-3); exact HelperPlace demographic-filter enumeration (1-2); "marketplace's fundamental function" framing (1-2); "centralized matching near-optimal when preferences easy to describe" (1-2).

**Caveats:** Quantitative skill/health stats = one **2018 SingHealth pilot, n=100** (directional only). **WFA not yet in force (~end-2027) and excludes domestic workers.** Most regulatory/competitor evidence is **Singapore-specific** — HK/Gulf unverified.

**Key sources:**
- Competitors: helperplace.com, helperchoice.com, searchmaid.com.sg
- Features: pmc.ncbi.nlm.nih.gov/articles/PMC8961118 (SingHealth), helperchoice.com/c/domestic-helper-profile, gentlehelp.com.sg interview guide
- Regulatory: mom.gov.sg (work-permit employment rules; EA service agreement), jonesday.com (WFA analysis), coconuts.co (stereotype reprimand)
- Algorithm/metrics: arxiv.org/pdf/2106.01941, shaped.ai/blog/modern-ranking-models, algolia.com cold-start, a16z.com/13-metrics-for-marketplace-companies, cobbleweb.co.uk & point-nine marketplace-liquidity
```
24 sources fetched · 111 claims extracted · 25 verified · 20 confirmed · 5 killed
```
