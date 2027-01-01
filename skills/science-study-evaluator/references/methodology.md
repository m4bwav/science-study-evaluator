# Study Appraisal Methodology (living document)

Version: 2027-01-01.1 · Read by [SKILL.md](../SKILL.md) at Step 1 of every appraisal. Kept separate so a
refresh can change the checklist without touching the skill. Schedule in `evergreen.json`, findings in
[RESEARCH.md](../RESEARCH.md), every change in [CHANGELOG.md](../CHANGELOG.md); retrieval routes in
[fetch-routes.md](fetch-routes.md).

## 1. Provenance & citation integrity
- Locate the primary source. Verify the citation actually matches: authors, journal, year,
  DOI must resolve to the claimed paper. A mismatched or invented citation is the hallmark
  of AI content farms: it discredits the article even when the linked paper is real.
  Before a Fabricated / misattributed verdict, reread the paper passage the article cites and
  confirm it does not say what the article attributes to it; a wrong verdict here costs most.
- Map the messenger chain: paper → press release → aggregator/blog/social. Compare claims
  at each hop; look for press-release fingerprints (identical phrasing, quotes only from PR).
- Check integrity status: Retraction Watch Database, PubPeer comments on the paper. Also check
  the paper's load-bearing citations (the meta-analysis or headline study it leans on): the
  Crossref record (`api.crossref.org/works/<DOI>`) carries retraction and correction notices.
  Since Jan 2025 the Retraction Watch database is inside the Crossref API (filter
  `update-type:retraction`; also a daily CSV at gitlab.com/crossref/retraction-watch-data). Crossref
  calls retractions comprehensive but corrections and expressions of concern incomplete, so check
  PubPeer and the journal page for an EoC. For a venue you don't know, run the Retraction Watch
  Hijacked Journal Checker.
- Sample recycling: scan the author's other papers from the surrounding 12 months. Same
  demographic, similar n, overlapping submission dates = likely the same dataset sliced twice;
  the abstract's "N participants" then reads more general than the sample is.
- Publication-status drift. A preprint does not stay one. When the article under review is more
  than a few months old, re-check the paper's status NOW: published, retracted, superseded by a
  later version? In economics and the quantitative social sciences a working paper often
  circulates two years or more before a journal accepts it, and neither Crossref nor RePEc
  shows the accepted version. The author's own homepage or CV is usually the only place that
  says "accepted at <journal>", so check it. Grade the article against what was knowable when
  it was written, and report the paper's current status separately.
- Mirror check on the article's own recency claim. Compare the article's date to the paper's. An
  outlet calling a 15-month-old paper "new" has manufactured the freshness, and a gap that long
  is usually long enough for the same team to have published again from the same sample. Search
  for later papers on the same trial or cohort before writing; a companion paper the article
  ignores belongs in the review.

- Fraud screen when the result is too good. Single centre, an effect far outside the field's usual
  range, and a preprint or low-scrutiny venue together raise the prior that the data are invented
  (Wilson 2023 ch. 9, "fraud hates a crowd"). Then ask the question out loud and check PubPeer,
  raw-data availability and the authors' field and publication record (ORCID, Scholar). Where
  integer-scale means and n are printed, run `paper_meta.py grim <mean> <n>` (GRIM, Brown and
  Heathers 2017); with raw data, look for duplicate rows and shared birthdays. Each is a screen,
  never proof. Code `fraud-prior-high`.
- Zombie number. A load-bearing statistic cited with no primary source: follow the citation chain
  to its first appearance and record what it measured and when; a chain that ends nowhere is
  reported as such (Bergstrom and West 2020 ch. 5).

## 2. Venue
- Peer-reviewed journal vs preprint vs conference abstract. Preprint ≠ wrong, but unvetted.
- Journal legitimacy: indexed (MEDLINE/Scopus)? Reputable publisher? Predatory signs:
  fake metrics, pay-to-publish spam, absurdly broad scope, days-long "peer review".
  Indexing holds are signals, not verdicts: since Sep 2026 NLM has paused MEDLINE/PMC
  indexing of new Scientific Reports papers pending re-evaluation (typically 7-10 months),
  so a recent Sci Rep paper with "No PMID" is expected; note the hold, grade the paper.
- Paper-mill era (2025-26): fraud is industrial. Screening tools now in use include
  Papermill Alarm (Clear Skies), STM Integrity Hub, Pangram (AI-generated text),
  Grounded AI (citation-context); a 2025 ML screen flagged 250k+ suspect cancer papers.
  Suspect: template phrasing, tortured phrases, unverifiable data/authors, citation rings.

## 3. Design vs claim
- Hierarchy: systematic review/meta-analysis > RCT > prospective cohort > case-control /
  cross-sectional > case series > mechanistic/anecdote. Does the design carry the claim?
- Cross-sectional and case-control designs support association only: police causal verbs
  ("causes", "leads to", "debunks", "proves").
- RCTs: CONSORT 2025 statement (30 items; new: prespecification changes, harms, data
  sharing, intervention delivery, patient involvement). Prospective registration? Primary
  outcome switching?
- RCT integrity: Table 1 with only one or two baseline variables, or an imbalance larger than
  chance would give, and arms of very different size with no declared ratio (who was randomised:
  patients, wards, sites?) are fraud or mislabel screens for implausible results, not routine
  verdict factors; CONSORT advises against significance tests on baseline tables (Wilson 2023
  ch. 9). "Open randomized trial and an observational study" is graded as observational. Stopped
  early for benefit: treat the effect as an upper estimate; truncated trials overstate it (Bassler
  et al., JAMA 2010). Codes `sparse-table-1`, `arm-ratio-unexplained`, `stopped-early`.
- Non-randomized: confounding control, selection (treatment-seeking vs population-based),
  reverse causation. Tools: Cochrane RoB 2 (RCTs), ROBINS-I v2 (2025), GRADE for
  body-of-evidence certainty (GRADE Book supersedes the Handbook by end of 2026;
  GRADErater automation in testing).
- Rivals before the verdict. Name at least two other explanations for the headline result (chance,
  selection, confounding, reverse causation, placebo or natural history) and the design feature or
  number that rules each one out. A rival nothing rules out goes in the review as a limit.
- Testable as stated? For a therapy or product claim, find the outcome its promoters say it changes. If
  they name none, say the effect only shows outside trials, or spread it over many unnamed holistic
  effects, the claim cannot be tested as stated: say so instead of grading evidence. "Trials can't
  capture this" is answered by the measurable outcome they already promise (pain, sick days, a lab
  value). Personal testimony cannot settle a link that only population data can show (a vaccine and
  a rare outcome), whichever way it points.
- Borrowed evidence. A seller of a program or device often cites sound papers, none of which tested it.
  Strip the offer to "if I do X, there is a Y chance that Z happens"; a missing Y is "not stated", and a
  missing X or Z ends the appraisal there. List the seller's reasoning steps and label every cited paper:
  tests the product, tests a step, or neither. "This brain area differs in the condition" and "exercise
  reaches this brain area" are steps; only the first label counts toward the verdict. Then look for the
  tests the seller did not cite: `PM product "<name>"` (ERIC and Europe PMC; older names with `--also`).
  None found is "no direct test found", grade *Weak*; it is not "shown not to work". A promise to help
  every school subject, or every child with a condition of several causes, needs the cause it works on
  named (Willingham, When Can You Trust the Experts?, ch. 5, 7).
- Surrogate and lab-to-life leaps. When the measured outcome is a marker (a blood level, an antioxidant
  score, a scan feature) and the claim is about disease or death, name the marker, name the claimed
  outcome, and grade the claim one step down unless trials link the two. In vitro, animal or
  mechanism results headlined as a human benefit are mechanism evidence only (Goldacre, Bad Science,
  ch. 6, 11).
- Expectancy. Participants who know they are treated, are watched, or hear the publicity improve on
  subjective outcomes anyway (Hawthorne, placebo; ritual such as pill count or injection changes its
  size). An unblinded subjective outcome, or a publicised pilot with no control (a school fish-oil
  "trial"), shows nothing about the treatment (Bad Science, ch. 5, 7-8).
- Comparator per endpoint. "Randomized crossover" describes the trial, not each result. For the
  headline number, ask which arms actually measured it. If the blood draws, or any other outcome,
  were taken in only one arm, that result is a single-arm before/after inside a randomized wrapper:
  apply the single-arm checks below to it, and say so in the verdict (Tuunanen 2026: vibration vs
  nitroglycerin plus vibration, biomarkers described only around the combined session; sham group
  MRI only). Treat "either treatment alone gave under half the effect" the same way: find which
  measure that sentence comes from before attaching it to the headline number. Confirm in the
  supplement before calling a measure absent.
- Single-arm pre/post (feasibility pilots, open-label extensions, most supplement trials): there
  is no counterfactual, so every within-person change carries practice effects, placebo, regression
  to the mean and natural history inside it. Three checks.
  (a) Find the registered primary outcome and read it literally. Feasibility pilots almost always
  name compliance or retention; the efficacy measures are secondary and openly unpowered. Get the
  published protocol paper, not just the registry record: protocols state the power position in the
  authors' own words ("formal estimates of power are not required"), which is the cleanest quote
  there is against an efficacy headline. ClinicalTrials.gov is robots-blocked to WebFetch, so the
  protocol paper is usually the faster route anyway ([fetch-routes.md](fetch-routes.md)).
  (b) Hold-out / negative-control outcome. Search the battery for a measure that theory says should
  NOT respond to the intervention: a crystallized or premorbid-IQ test in a cognition study, a
  symptom the agent has no mechanism for, an outcome fixed before exposure could act. If it moved,
  it calibrates the artifact floor for every other outcome measured the same way. If it moved the
  MOST, the battery is measuring repetition. Put the hold-out result next to the headline result;
  that comparison does more work than any argument about the p-values.
  (c) Count the outcomes, say which survive a multiplicity correction, then say plainly that
  surviving correction is not the same as surviving the missing control arm. Multiplicity and
  confounding are separate objections; conflating them lets the paper off the harder one.
- Equivalence and non-inferiority claims (any trial or article saying "equivalent", "as good as",
  "no different from"): find the prespecified margin, the largest difference the authors call
  unimportant. Equivalence is shown only when the whole CI (90% for TOST, the two one-sided tests
  convention) sits inside ±margin. "Equivalence defined as P > 0.05" is absence of evidence relabelled
  as evidence of absence, and it gets easier the fewer people finish. If no margin is stated, use the
  difference the power calculation was built on as the authors' implied margin and run the check
  yourself on their reported CIs, in each sensitivity analysis. Say which way the CI escapes the margin:
  a comparator that might be better is a different story from one that might be worse. Reporting
  standard: CONSORT extension for non-inferiority/equivalence trials (Piaggio, JAMA 2012); a CONSORT
  2025-aligned version is registered with EQUATOR as under development (May 2025).
- Comparator and phase design in sponsored trials. Ask who was enrolled relative to the product: a
  trial of habitual users randomised to "continue" vs "quit" answers a different question from one in
  naive users or one against the product's real competitor (SWITCH 2026: 76% habitual diet-drink users,
  no sugar-sweetened arm). Check whether the headline timepoint was in the original protocol; a
  voluntary extension added by amendment self-selects its completers. Check the n behind each
  secondary outcome: "no harm" read off a subsample (31 blood draws of 220 completers) is unpowered in
  both directions, and the direction of the few significant secondaries matters for spin.
- Umbrella reviews and meta-meta-analyses (reviews of meta-analyses): an umbrella can never hold
  more information than the primary studies underneath it. Check (a) overlap, as the corrected
  covered area (CCA): high overlap means several meta-analyses re-count the same cohorts, so seven
  reviews may be one evidence base viewed seven ways; (b) the AMSTAR-2 ratings of what was pooled
  (the BMJ 2025 paracetamol umbrella rated 7 of 9 reviews critically low); (c) whether the
  quality-restricted estimates are reported with CIs. "Attenuated and, in several models,
  approached the null" with no numbers in the abstract is a conclusion without its evidence;
  "several" also means not all; (d) whether the pooled effects were measured the same way. An average
  over controlled trials, before-and-after gains and correlations ranks designs, not remedies, and a
  "robustness" score that counts studies and pupils says nothing about design (Hattie grants both for
  his own ranking: Visible Learning: The Sequel, ch. 2).
- Confounding-design check for observational exposure-outcome claims. When a common exposure (a
  drug, a food, screen time) is linked to a heritable outcome, familial confounding is the default
  suspect. Look for (a) sibling comparisons, which cancel shared genes and household, and (b)
  negative-control exposures: the same exposure at a time it cannot act (before pregnancy, paternal
  use, after diagnosis). A negative control carrying an association as large as the real exposure
  (Luo 2026: pre-pregnancy paracetamol HR 1.12/1.24 vs the pooled pregnancy RR 1.17/1.29) says the
  signal comes from who gets exposed. This is the observational twin of the single-arm hold-out
  outcome. Also give the pro-causal side its best argument: exposure misclassification biases
  toward the null, and sibling designs amplify it because only discordant pairs carry information.
  Say whether the negative control answers that argument.
- Qualitative (interviews, focus groups, thematic analysis): report against COREQ (32 items)
  or SRQR. Supports description of experience, never a "toll", "effect", or "impact" claim.
  Check: number of coders (single author = single coder), reflexivity statement, saturation,
  member checking, and whether participants were selected on the exposure (recruiting only
  heavy users and then finding dependence themes is circular). Self-reported perception of a
  cognitive change is not a cognitive measure; say so explicitly in the verdict.
- Quantitative observational (cohort/panel regressions; economics, epidemiology, psych): the
  claim rests entirely on controls, so read the specification table, not the abstract. Check:
  (a) Coefficient movement across specifications. How far does the headline estimate shrink as
  controls are added? A drop from 0.039 to 0.026 when cognition, SES and schooling enter says a
  third of the raw association was measurable confounding, and raises the obvious question about
  the confounding nobody could measure. Report the sequence, never the best-looking column;
  Oster-style bounds quantify this when the authors supply them.
  (b) Units. Economics reports effects per standard deviation of the exposure, usually in log
  points, where a coefficient of 0.026 means roughly 2.6%. Translate before judging size.
  (c) Post-treatment controls: a variable measured after the exposure (schooling, occupation)
  can absorb the very mechanism under study, so the "fully controlled" column may be the wrong
  one to headline.
  (d) The authors' own causal language. A good observational paper contains an explicit
  disclaimer sentence; find it and quote it next to the article's headline.
  (e) Coarse controls leave residual confounding. A confounder entered as years of schooling or
  highest degree is measured with error (school quality, homeschooling and reading at home all
  vanish into one number), and whatever the control misses leaks into the exposure's coefficient.
  So "persists after controlling for education" is a fair claim, while "not reducible to
  education" is a stronger one the design can't make. Watch for that upgrade in abstracts.
- N-of-1 self-tracking (wellness videos and posts: one person's repeated lab tests read against a
  diet or habit log, with population studies borrowed to set targets). Grade the cited studies and
  the personal analysis separately; the first can be solid while the second is weak. Check:
  (a) Matrix and units. Are the personal numbers measured on the same sample type and assay as the
  population cut-off? Finger-prick or dried whole blood is not venous plasma (whole-blood
  tryptophan runs near half the plasma value). If every personal point falls past a population
  extreme, suspect the matrix before the biology.
  (b) Time is the confounder. Over a few years, age and calendar date are one variable, so a
  personal trend called "age-related" also carries kit, lab and handling changes and every habit
  that drifted. Compare the slope to the cited population aging slope; one many times faster is
  not aging. Any input that trended will correlate with a trending outcome, so ask whether the model
  includes test date or detrends.
  (c) Count the inputs screened. A food log plus an app's nutrient totals is dozens to hundreds of
  tests against 20-30 blood draws; at p < 0.05, about 5 hits per 100 inputs come from noise. If the
  count isn't given, say the hit list can't be judged.
  (d) Home-made indices. A ratio whose denominator is the headline variable restates it; a rising
  ratio "supporting" a falling denominator is the same evidence counted twice. Ask whether the index
  was ever validated against a direct measure.
  (e) The seller of the measurement. When the presenter earns from the test kit or the tracking app,
  say so even when it's disclosed; it predicts that the measurement gets read as finding a problem.

- No branch fits the design. Write out the general principle that joins the measured result to
  the headline ("when X is measured, Y is true") and test it five ways: is it true; is it limited
  as it should be; does a stronger principle outrank it; does the field accept that kind of
  principle; are this result and this headline fair instances of it. The proxy alert in §4 is the
  last test applied to one case.

- Prediction and risk models (risk scores, forecasts, ML classifiers): is performance reported on
  data the model never saw (temporal or external validation)? AUC or R-squared on the training data
  rewards fitting noise (Silver 2012 ch. 5); count candidate predictors against events. Reporting
  standard: TRIPOD+AI (Collins et al., BMJ 2024; replaces TRIPOD 2015). For a claim that a model
  detects a trait, ask what in the training records differs between classes apart from the trait
  (Bergstrom and West 2020 ch. 3). Code `in-sample-only`.
- Weak baseline: "our method beats X" when the authors ran X themselves. Look up the score X's own
  makers published on the same test; if the new method loses to that figure, the gain is over a
  badly run X. A baseline at zero or at chance points to a broken run. Different settings can
  explain a gap, so ask for them before calling it unfair. Code `weak-baseline`.
- Adjustment set. "Adjusted for everything" can add bias: controlling a common effect of exposure
  and outcome (a collider) or a mediator opens or closes the wrong path (Pearl 2018 ch. 4). Ask
  whether the authors justify each covariate or publish a causal diagram (DAG, a green flag); do
  not try to derive identifiability yourself. Code `adjustment-set-unjustified`.

## 4. Sample & measurement
- N per group, especially controls. In pooled/multi-cohort studies, check whether the
  flashiest number comes from the smallest or most biased subsample.
- Sampling frame: clinic patients vs general population; demographic bounds on generalizing.
- Proxy alert: is the measured quantity what the headline says? (BOLD synchrony ≠ blood
  flow; food-frequency surveys ≠ diet; self-report ≠ behavior.)
- Blood level as a proxy for brain clearance. A higher concentration of a brain-linked protein in
  blood after an intervention can mean more leaving the brain, less being removed by liver and
  kidney, other tissues producing it, or a change in blood volume. Ask whether any tracer followed
  the molecule from source to vein in humans; animal tracers support a mechanism without validating
  the human inference. Find any dilution correction, what n and session it came from, and which way
  it pushes; report the change with and without it (your arithmetic). Report the markers that stayed
  flat: they can argue against a general concentration artefact, and they test the authors' story for
  why some moved. Time of day and hours lying down belong in the same check.
- Composite and latent exposures. When the exposure is a factor score, index, or composite
  rather than one measured thing, get the item list and the loadings before accepting the label.
  The score is a weighted sum of its items, so two people with completely different item
  profiles land on the same number. Ask: could someone score high on this without the behaviour
  named in the headline? If yes, the headline is about a construct nobody measured. Naming a
  factor after one of its high-loading items is the most common quiet error in psychology and
  economics coverage, and it sticks because the factor's own name is an author's choice too.
  Quote the loadings in the verdict; the list is usually more persuasive than the argument.
- Ability and knowledge exposures (cognitive-epidemiology and "IQ predicts attitude X" papers).
  A short vocabulary test (GSS Wordsum: 10 items) measures crystallized knowledge, which grows
  with reading, schooling quality and home language, not reasoning capacity alone. When the
  outcome is a cultural or religious position, the reverse path is live: the same subculture
  can shape both reading habits and the belief (Sherkat, JSSR 2022, on fundamentalism and
  Wordsum). Check whether fluid measures (abstract reasoning, numeracy) agree, and with what n;
  in long-running surveys such modules usually ran in fewer waves than the headline measure. Calling Wordsum "verbal
  intelligence" or "cognitive ability" in the headline is a proxy upgrade; grade it as one.
- Single-item outcomes standing in for a scale. When the headline construct normally has a
  validated multi-item scale (Christian nationalism, loneliness, wellbeing) and the paper uses
  one or two survey items because that is what a long-running survey carried, say so. Read
  each item literally and ask what else it measures: an item about a court ruling partly
  measures civics knowledge, which correlates with the exposure by construction.
- Completers only. In a trial, dropouts tend to be the people who did badly or had side effects, so an
  analysis of completers flatters the treatment. Downgrade when there is no intention-to-treat result,
  or attrition passes about 20% or differs between arms. Check the inclusion criteria too: trials
  that recruit ideal patients (younger, no other illness, no other drugs) do not speak for the people
  the claim is about (Bad Science, ch. 4, 11).
- Long-horizon attrition. In multi-decade cohorts, state retention from the baseline wave to the
  outcome wave as a number (e.g. 14,870 children at age 10 → 6,952 in the wage regressions,
  47%). Then ask whether dropout correlates with the exposure, and which way the resulting bias
  runs. Losing the exposed people whose lives went worst turns a null into a positive finding
  with nobody doing anything wrong.

- Selected on a common effect? Hospital patients, survivors who reached care, survey responders,
  users still on an app: when both exposure and outcome affect who got into the sample, an
  association can appear or vanish with no causal link (Berkson; Pearl 2018 ch. 6). Name the
  selection step and which way it bends the result. Code `collider-selection`.
- Outside the observed range. Name the range of the exposure (dose, age, era, price) the sample
  actually covered; a headline beyond it rests on n = 0 for that claim, however big the study
  (Silver 2012 ch. 1). Code `outside-observed-range`.

## 5. Statistics
- Effect sizes with CIs, not just p-values. Tiny d with huge N = real but possibly trivial.
- Multiple-comparisons handling; subgroup fishing; composite indices that amplify weak
  signals; clusters of p just under .05; internal inconsistencies between reported numbers.
- Clustering. Pupils in schools, patients in practices, people in villages are not independent. If
  the unit randomised or sampled is the group, the analysis must account for it; a big n analysed
  person by person overstates precision and the p-value (Bad Science, ch. 14).
- Mined number. When the headline figure is one of dozens of comparisons in a report whose own
  summary says no change, it is chance until shown otherwise, whoever picked it (ch. 14).
- Replication context: independent reproduction? Single-study novelty in replication-crisis
  fields (social psych, nutrition epi, candidate genes, small-N neuroimaging) gets a lower prior.
  When looking for a replication, check the cohort: the same finding in the same dataset is not
  one. A different national cohort, a different birth year, same sign is.
  Check fidelity too: a study cited as confirming or refuting an earlier one may differ in population,
  prior treatment, dose, route or duration. List the differences; one that bears on the proposed
  mechanism means it answered a different question, and either side may lean on that gap.
- Translate the headline effect into something a reader can feel: a percentile of the exposure
  plus a concrete unit (percent, years, currency, absolute risk per 1,000). Label it as your own
  arithmetic on their coefficient, not a number from the paper. "Precisely estimated and small"
  is a common and useful verdict; both halves of it need saying.
- When no magnitude is reachable (paywalled, outlet reported only "significant"), say so in the
  verdict, note that a large N makes significance cheap, and name the one number to look for
  if the PDF turns up (usually the coefficient's movement from the bare model to the full one).
  Don't invent a translation.
- Quantity words in the article ("many", "most", "significantly") with no number beside them are a
  flag, and so is precision finer than the design can support (decimals on a 40-person survey).

- Test accuracy is not PPV. For a screening or diagnostic claim, get the base rate in the tested
  group, sensitivity and specificity, and run `paper_meta.py ppv <prevalence> <sens> <spec>`: at a
  low base rate most positives are false (Silver 2012 ch. 8). Code `ppv-missing`.
- Treatment benefit: run `paper_meta.py nnt <risk_control> <risk_treated>` and report NNT (or NNH)
  with the time frame, next to the harms (Wilson 2023 ch. 6).

## 6. Interests
- COI declarations vs author affiliations: a commercial affiliation with no matching
  disclosure is a red flag in its own right.
- Funding source and its role. Who is promoting the finding, and what do they sell?
- Manufactured doubt. When coverage disputes a strong consensus, look for the pattern: dissenting
  experts trained in another field, counter-studies paid for by the party that gains, "both sides"
  framing, a demand for total proof, normal debate over details read as no consensus. A pattern, not
  proof of bad faith in any one case; check each dissenter's field and funding.
- Harms parity. Are adverse events reported with the same prominence as benefits, in the same
  paper? Side effects in a supplement, a separate later paper or not at all are a finding (ch. 11).
- Body of evidence. For a review or a run of trials: a field dominated by small positive trials or a
  lopsided funnel plot hints at publication bias (weak below about ten studies, and asymmetry has
  other causes); the same trial published twice and pooled twice inflates the estimate; effects that
  shrink as trial quality rises point to bias, so discount the pooled effect (Bad Science, ch. 4, 11).
- Contested-citation check: when an article leans on a secondary source (e.g., a famous
  review), check how the field actually received that source.

## 7. Spin delta
- Quote the paper's own hedged conclusion next to the article's claim. Grade the
  exaggeration: none / mild / severe / fabricated.
- Scope ladder for each hop. Place the claim at every hop on one rung: causes; may be a factor
  in; correlates with, in some groups. A hop that climbs a rung added the spin; name the rung
  it started on and the one it reached. A null or "fits within" result sits below the bottom
  rung, so any hop that turns it into a benefit has climbed.
- Role and condition dropped. A limitation or concession in the paper quoted as its finding, or
  the main claim quoted with its stated limiting condition ("in this sample", "among habitual
  users") cut off, is spin even when the quoted words are exact.
- Grade omission as well as exaggeration. A two-sided result reported one-sided is spin even
  when every quoted sentence is accurate: if the same table carries a larger finding in the
  unsurprising direction and the article skips it, say so.
- Association vs causation inversion. "Not linked" or "no link" for a paper that found an
  association and argued it is not causal is spin in the reassuring direction. It is common in
  debunking coverage because the practical takeaway is correct. Grade it (usually mild) and give the
  accurate headline ("linked, but probably not causally").
- A rescue after a failed test. When an author or promoter explains a null or a missed prediction
  by a dose, duration or subgroup the protocol never named, the excuse arrived after the data: grade
  it as spin and report the result as null.
- "No evidence of harm" reported as "safe" or "no risk" needs a design powered to show safety;
  otherwise it is absence of evidence relabelled, the coverage form of the §3 equivalence point.
- Counting hits. A claim backed by a list of agreeing studies, with no systematic review and no
  word on the studies that disagree, is selection; look for the review before crediting the list.
- Number not in the source. If the article's headline figure does not appear in the source's own
  summary, find where it came from. Trust the summary unless the article shows its arithmetic; a
  "doubling" re-derived from one table row is a mined number (§5).
- Commissioned stories. "Scientists have found the formula for the perfect X" and sponsor-run
  surveys are PR with no study behind them; say so and stop instead of appraising (ch. 12). Check
  odd samples too: "70% of women" may mean 70% of one website's self-selected visitors (ch. 14).
- Diff the preprint against the journal version. When a preprint exists, compare title and
  conclusion. Softening during review ("increases" to "is associated with") is a green flag for the
  paper and hands you the exact claim the coverage should not be making. Also check whether a
  headline names one component of a combined intervention.
- Outlet text you can't reach. Don't copy a paywalled article from an archive or mirror. Grade the
  outlet's own public post and rewrites that cite it, say in the verdict that the article body was
  not read, and limit its spin grade to what those show.
- Locate the hop that added the claim. Causal language can enter at the paper ("appeals to"),
  the press release, the author's interview with the outlet, or the outlet's headline. Grade
  each hop separately: an outlet that faithfully quotes an author's overconfident interview is
  not the spinner, and blaming the journalist for it misreads the chain.
- Check the outlet's standing thesis. A blog with a named angle (a contrarian book, a
  newsletter with a thesis) selects which half of a result gets written up. That is not fraud
  and should not be graded as fraud, but it explains the selection and belongs in the review.
  The same goes for the author: a scholar whose books argue a thesis isn't conflicted in the
  financial sense, but it predicts which way the framing leans. Say it; don't grade it as a COI.

- P-value reversed. "p = 0.01, so 99% sure it's real" or "only a 1 in 100 chance this is a fluke"
  swaps the chance of the data given no effect for the chance of no effect given the data
  (Bergstrom and West 2020 ch. 9). Code `p-reversed`.
- Narrowed comparison. "A has more X than B" where the study measured one subtype of X, or only A
  (Bergstrom and West 2020 ch. 10). Code `narrowed-comparison`.
- Survivor-only null. Outcomes recorded only for cases that survived an earlier stage measure what
  happens after it; a null reported as "X doesn't help" climbed the ladder (Pearl 2018 ch. 9).
  Code `survivor-null`.

### Figures (when the paper or article shows a chart)
Name each failure and give the corrected reading ("the bar looks 4x taller; the numbers say 1.8x").
- `no-source`: no named data source, or the counted category is undefined (Cairo 2019 ch. 3).
- `fig-truncated-bars`: bar or area baseline above zero; compare visual ratio with true ratio (Few
  2006 p. 56; Knaflic 2015 ch. 2). Lines may start near the data.
- `cause-aligned-crop`: time axis starting at the event the caption credits; also uneven time
  intervals on x (Cairo ch. 2, 6; Knaflic ch. 2).
- `count-no-denominator`: counts across groups of very different size; ask for rates and the
  reference group (Cairo ch. 4).
- `wrong-denominator`: a rate per something other than what is exposed to the risk. Deaths of walkers
  per resident and per walk can rank the same cities in opposite order (Schryvers 2020 ch. 4).
- `newest-open`: a rise or fall that rests on the last period or two of a count that is still being
  reported (cases, deaths, papers, sales). Ask on which day it was counted and compare each period at
  the same age; a change of definition or method inside the series is the other suspect.
- `pct-vs-points`: a change between two percentages given as "X%" without saying points or
  relative (Cairo ch. 3).
- `band-no-coverage`, `crisp-overlap`: an interval with no stated coverage, or estimates shown with
  no interval at all (Cairo ch. 5).
- `mean-only-skewed`: one average for a skewed outcome such as income (Cairo ch. 4).
- `ecological-claim`: individual conclusions from region or country aggregates; check a split by
  a confounder for a reversal (Cairo ch. 6).
- `causal-caption`: causes, drives, boosts over an observational chart (Cairo ch. 6).
- `fig-dual-axis-link`: two axes implying a link the data do not show (Knaflic ch. 2).
- `fig-area-size`, `fig-3d-distortion`: circles or bubbles compared by size (readers misjudge area),
  3D or tilted shapes that hide or distort values, a pie whose slices are not one whole (Few
  pp. 47-55, 72; Knaflic ch. 2).
- `fig-stacked-middle`: a change claimed in a middle stacked segment, which the eye cannot judge
  (Few p. 116).
- `fig-red-green`: the key contrast carried by red versus green alone (Few pp. 61, 132).
- `fig-selective-highlight`: a highlight that hides contrary points (Knaflic ch. 4).

## 8. Verdict scale

| Verdict | Meaning |
|---|---|
| Solid | sound design for the claim, decent venue, meaningful effects, faithful reporting |
| Real but overhyped | legitimate study, distorted framing (in coverage, or in the paper's own abstract and the author's interviews; say which hop) |
| Weak | real but underpowered, confounded, or proxy-measured beyond its claims |
| Junk / predatory | venue or methods disqualifying |
| Fabricated / misattributed | citation doesn't check out, or integrity flags on the paper |

## Changelog
Full history with reasons: [CHANGELOG.md](../CHANGELOG.md). The C- ids below were assigned before the
skill was published; the public changelog summarises them under its first entry.
- 2027-01-01: §3 borrowed evidence (a product with no paper of its own), umbrella point (d). Source: C-20270101-1.
- 2026-12-30: §7 Figures, newest periods still open, wrong denominator. Source: C-20261230-1.
- 2026-12-25: §3 weak baseline. Source: C-20261225-1.
- 2026-11-21: §1 fraud screen, zombie number. §3 RCT integrity, stopped early, prediction models,
  adjustment set. §4 collider selection, observed range. §5 PPV, NNT. §7 p reversed, narrowed
  comparison, survivor null; Figures block. Source: C-20261121-1.
- 2026-11-19: §3 surrogate and lab-to-life leaps; expectancy. §4 completers only, ideal patients. §5
  clustering; mined number. §6 harms parity; body of evidence. §7 number not in the source;
  commissioned stories. Source: C-20261119-1.
- 2026-11-18: §3 testable as stated; §5 replication fidelity; §6 manufactured doubt. Source:
  C-20261118-1.
- 2026-11-14: §3 rival explanations before the verdict. §7 rescue after a failed test; "no
  evidence of harm" as "safe"; counting hits. Source: C-20261114-1.
- 2026-11-13: §1 reread the passage before a misattribution verdict. §3 five warrant tests when
  no branch fits. §5 quantity words without numbers, false precision. §7 scope ladder per hop;
  concession or stripped limiting condition as spin. Source: C-20261113-1.
- 2026-11-04 (endpoint update): §3 comparator per endpoint. §4 blood level as a proxy for brain clearance. §7 preprint vs journal diff; outlet text you cannot reach. Source: C-20261104-1.
- 2026-10-11 (v8): §3 n-of-1 self-tracking branch (matrix and units vs the population cut-off,
  time as the confounder, count the inputs screened, home-made indices, the seller of the
  measurement). Source: C-20261011-2.
- 2026-10-01 (v7): §3 coarse controls leave residual confounding ("persists after" vs "not
  reducible to"). §4 ability/knowledge exposures (vocabulary is crystallized, reverse path via
  subculture, check fluid measures and their n) and single-item outcomes standing in for a
  scale. §5 what to say when no magnitude is reachable. §7 locate the hop that added the causal
  claim; author's standing thesis. §8 "overhyped" can originate upstream of coverage.
  Source: C-20261001-1.
- 2026-09-30 (v6): §3 equivalence/non-inferiority check (prespecified margin, 90% CI inside ±margin,
  implied margin from the power calculation, "P > 0.05 = equivalent" as an error) and a
  sponsored-trial comparator/phase check (habitual users, amended extensions, subsample n behind
  "no harm"). §1 Retraction Watch data via Crossref, EoC gap, Hijacked Journal Checker. Sources:
  C-20260930-1, C-20260930-2.
- 2026-09-28 (v5): §3 umbrella-review branch (overlap/CCA, AMSTAR-2 of the pooled reviews, restricted
  estimates with CIs) and a confounding-design check (sibling comparisons, negative-control
  exposures, and the misclassification counter-argument). §7 association-vs-causation inversion
  ("not linked") as reassuring-direction spin. Source: C-20260928-1.
- 2026-09-16 (v4): §3 single-arm pre/post branch (registered primary outcome read literally, the
  protocol paper's own power statement, the hold-out / negative-control outcome as the artifact
  floor, and multiplicity vs the missing control arm as separate objections). §1 mirror check on
  the article's recency claim and on companion papers from the same sample. Source: C-20260916-1.
- 2026-09-15 (v3): §1 publication-status drift (a working paper's status changes; the author's
  homepage is often the only source). §3 quantitative-observational branch (coefficient movement
  across specifications, per-SD log-point units, post-treatment controls, the authors' own causal
  disclaimer). §4 composite/latent exposures (get the loadings; a factor is not its loudest item)
  and long-horizon cohort attrition as a stated retention number with a bias direction. §5
  same-dataset vs same-finding for replication, and translate the effect into a felt unit. §7
  omission as spin, and the outlet's standing thesis. Source: C-20260915-1.
- 2026-09-02 (v2): Added qualitative branch to §3 (COREQ/SRQR, single-coder, selection on
  exposure, perception ≠ measure); §1 now checks load-bearing citations for retraction and
  scans for sample recycling across an author's recent papers. Source: C-20260902-2.
- 2026-08-31 (v1): Initial baseline. Sources: CONSORT 2025 statement (BMJ/Lancet/Nat Med,
  Apr 2025); GRADE Book transition + GRADErater; ROBINS-I v2 (2025); Cochrane Methods
  Report 2025; paper-mill detection landscape 2025-26 (Clear Skies, STM Integrity Hub,
  Pangram, Grounded AI).
