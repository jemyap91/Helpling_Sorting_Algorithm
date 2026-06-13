# Research Report: Customer-to-Maid Matching Algorithm for Helpling (MDW Placement)

_Compiled 2026-06-13. Synthesizes 20 adversarially verified claims (3-vote) for a cold-start, rules-based-to-ML matching system optimizing offer acceptance rate (target 80-90%), with placement success and 3-6 month retention as guardrails._

---

## Executive Summary

The dominant model across real MDW/domestic-help platforms (HelperPlace, HelperChoice, SearchMaid, Care.com) is **self-service browse-and-filter search with direct employer-helper contact**, not an algorithmic shortlist imposed on the customer. These platforms expose structured, filterable attributes — including sensitive ones like nationality, gender, language, age, maid type, skills, and experience — and the SG agency market historically marketed maids using explicit nationality stereotypes, which prompted a MOM advisory. For Helpling, the strongest matchable features are **task-specific skills** (e.g., clinical elderly-care tasks like BP/glucose monitoring, medication supervision), **language/dialect concordance**, **specificity of prior experience** (employer culture, children's ages/genders, cuisine), and structured attributes (experience, schedule, references, certifications). Singapore's Workplace Fairness Act (2025, in force ~end-2027) makes nationality/race/religion protected characteristics but applies only to employer-employee decisions and **excludes domestic workers** — so a customer-to-maid platform is not directly governed but operates in the law's policy shadow, making reliance on those attributes legally and reputationally risky. Algorithmically, two-sided matching theory shows that ranking by one-sided/reciprocal relevance (the Probability Ranking Principle) is sub-optimal in matching markets; optimal rankings must account for both sides' preferences and capacity constraints, supporting an MVP of hard constraints + soft weighted scoring with reciprocal signals, evolving toward learning-to-rank once data accrues.

---

## Findings

### Finding 1 — Incumbent platforms use self-service browse-and-filter + direct contact, NOT algorithmic shortlists
**Confidence: High** (multiple primary sources, unanimous votes)

- HelperPlace is a direct-contact marketplace: "As an employer, you can directly message any helper!" — disintermediation, no managed matching. [Claim 0; primary]
- HelperChoice is self-service: employers "Browse through 10,000 verified domestic helpers profiles... Contact them and schedule interviews directly" and retain "full control over the hiring process" — no algorithm-driven shortlist imposed. [Claims 2, 3; primary]
- SearchMaid is a **listing aggregator, not an agency**: it consolidates profiles from MOM-licensed agencies; agencies pay a subscription to list, employers browse free. Matching is filter-based search. [Claims 12, 13; primary]
- Academic taxonomy: two-sided marketplaces use three architectures — searchable directory of one side (Airbnb), both-sides search-and-contact (Care.com, Upwork), and centralized matching (Amazon Home Services, TaskRabbit). Most MDW incumbents sit in the second bucket. [Claim 11; primary, Management Science]

**Implication for Helpling:** An algorithm-generated shortlist (centralized matching) is a genuine differentiator in this market — incumbents leave matching to the customer's manual filtering.

### Finding 2 — Sensitive attributes (nationality, gender, language, age) are exposed as explicit filters across the market
**Confidence: High** (primary sources, unanimous)

- HelperPlace exposes Nationality, Gender, Language as filterable candidate attributes (live query params confirm e.g. `?nationality=Indonesian`). [Claim 1; primary]
- SearchMaid filters span nationality (Filipino, Indonesian, Myanmar, Indian, Sri Lankan, Bangladeshi, Cambodian, Mizoram, Manipur), maid type (New/Transfer/Ex-SG), age 23-60, ten languages, and region. [Claim 13; primary]
- SG agencies historically marketed maids with nationality stereotypes (Indonesian "more submissive/obedient", Filipino "more prideful... not as submissive", Mizoram "stronger physically") — a practice MOM responded to with an advisory banning insensitive advertising. [Claim 19; secondary]

**Implication:** The market normalizes nationality-as-filter, but it is precisely the area of regulatory/ethical risk (see Finding 4).

### Finding 3 — The features that most drive a "yes" are task-specific skills, language concordance, and specificity of experience
**Confidence: High** (peer-reviewed primary + platform secondary)

- Elderly-care roles demand specific clinical skills: 55% of FDWs performed home BP monitoring, 30% blood-glucose monitoring, 86% prepared/supervised medication — task-specific caregiving is a meaningful feature beyond generic "elderly care." [Claim 5; primary, peer-reviewed]
- Language/dialect concordance is concrete and matchable: beyond English, ~40% of FDWs could converse in Chinese/dialects and one-third in Malay with care recipients. [Claim 4; primary, pilot n=100 — medium-strength on representativeness]
- Specificity of experience drives fit assessment: previous employer nationality/culture, ages/genders of children cared for, specialized cuisine. "By being specific about your experience, your potential employer is able to know if you are the right fit." [Claim 14; secondary]
- Key evaluated profile attributes: expertise level, nationality, years of experience, specialized backgrounds (nursing/teaching/caregiving), specific skills (pet care, cuisine, infant care), references, certifications. [Claim 15; secondary]

**Implication for feature weighting:** Prioritize granular skill/task tags, language/dialect match, and structured experience fields over coarse demographic filters.

### Finding 4 — Regulatory & ethical constraints: nationality/race/religion are protected, but the law excludes domestic workers
**Confidence: High** (multiple corroborating legal sources)

- MOM work-permit rules: an MDW may only work for her employer at the declared residential address, may only perform domestic chores, and cannot work for other employers. [Claim 6; primary, MOM]
- Employers are responsible for the helper's upkeep — acceptable accommodation, adequate food, medical treatment. [Claim 7; primary, MOM]
- Singapore's Workplace Fairness Act (passed Jan 2025, in force ~end-2027) protects 11 characteristics — nationality, age, sex, marital status, pregnancy, caregiving responsibilities, race, religion, language, disability, mental health — but applies only to employer hiring/employment/termination decisions. [Claim 16; secondary]
- It explicitly enumerates nationality, race, and religion — the very attributes a matcher is tempted to filter on — signaling SG regulatory/ethical sensitivity. [Claim 17; secondary, split 2-1]
- The Act is scoped to employer-employee relationships and **excludes domestic workers** and non-employment matching; a customer-to-maid platform is not directly governed but operates in its policy shadow. [Claim 18; secondary]

**Implication:** Helpling can technically use nationality/religion filters (not directly governed), but doing so carries reputational/ethical risk and runs counter to SG's policy direction. Recommend treating these as soft, customer-initiated preferences (not default ranking weights), with audit logging, and never as exclusionary defaults.

### Finding 5 — Algorithm design: one-sided relevance ranking is sub-optimal; two-sided matching needs both preferences + capacity
**Confidence: High** (peer-reviewed primary sources)

- Ranking by one-sided/reciprocal relevance (the Probability Ranking Principle) is optimal for retail/media but **highly sub-optimal in two-sided matching markets** — optimal rankings must account for both sides' divergent preferences AND capacity constraints. [Claim 8; primary, WWW 2022]
- A successful match requires both sides to agree on mutual relevance, each side has limits on options it can evaluate, and consequently the optimal ranking for one participant depends on the rankings/relevances of all others in the market. [Claim 9; primary, WWW 2022]
- Match rate is a core marketplace metric: "the rate at which buyers can find sellers, and vice versa." [Claim 10; primary, a16z]

**MVP recommendation (synthesized):**
1. **Hard constraints / filters** (eliminate non-viable): MOM eligibility, salary/budget band, accommodation feasibility, schedule/availability, must-have task skills (e.g., infant care, elderly clinical tasks).
2. **Soft weighted scoring** on matchable, lower-risk features: task-skill overlap, language/dialect concordance, specificity-of-experience match (children's ages, cuisine, prior employer culture), references/certifications.
3. **Reciprocal/two-sided signal:** incorporate helper preferences (location, household type, salary floor) so shortlists reflect mutual relevance, not just customer fit — directly addresses Claims 8-9.
4. **Capacity awareness:** avoid concentrating all customers on the same few top-rated helpers; spread exposure to protect match rate and retention.
5. **Sensitive attributes:** expose nationality/religion only as opt-in customer preferences with low/auditable weight; never use as hard exclusionary defaults.
6. **Cold-start:** begin rules-based weighted scoring with weights set from domain priors (Finding 3). Define and instrument acceptance rate (% suggested shortlists accepted) and guardrails (placement, 3-6 month termination/transfer rate) from day one.
7. **Evolution path:** as accept/reject and retention data accrue, move from fixed weights → learned weights → learning-to-rank / two-sided optimization (per Claims 8-9), eventually collaborative filtering once interaction density allows.

---

## Caveats & Time-Sensitivity

- **Language/clinical-skill statistics** (Claims 4, 5) come from a single 2018-data pilot study (n=100) at SingHealth polyclinics; percentages are directional, not population-representative. Claim 4 carried a split (2-1) vote on representativeness.
- **Profile-attribute claims** (Claims 14, 15) rest on platform editorial/advice pages (HelperChoice guidance to helpers), not empirical studies of employer behavior — directionally reliable, not statistically proven.
- **Workplace Fairness Act** is passed but **not yet in force (~end-2027)**; scope details (small-employer exemptions, domestic-worker exclusion) come from law-firm analyses, and the Jones Day source predates final passage. Claim 17 carried a split (2-1) vote.
- **Live platform filters** (Claims 1, 13) reflect 2025-2026 site state and may change.
- **Refuted/uncertain:** HelperPlace HK's exact discovery model and some a16z "primary metric" framing did not survive verification — do not over-rely on HK-specific incumbent behavior.

---

## Open Questions

1. What is a realistic baseline acceptance rate for manual filter-based incumbents, to validate whether 80-90% is achievable for an algorithmic shortlist?
2. How do Hong Kong and Gulf regulatory regimes (vs. Singapore MOM) constrain matchable attributes — the verified regulatory evidence is Singapore-specific?
3. What helper-side preference data can be collected at onboarding to enable the two-sided/reciprocal scoring that theory (Claims 8-9) shows is necessary?
4. Which retention drivers (3-6 month termination/transfer) correlate with which match features, so guardrail metrics can feed back into weighting before ML data density is reached?
