# Research: science-study-evaluator

Related: [TESTS.md](TESTS.md).

Findings that back [SKILL.md](SKILL.md) and the checklist it loads, [references/methodology.md](references/methodology.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: critical appraisal of scientific studies and science journalism: reporting guidelines (CONSORT, PRISMA, STROBE, COREQ/SRQR), risk-of-bias and certainty tools (RoB 2, ROBINS-I, GRADE), metascience and replication, research-integrity and paper-mill/AI-fabrication detection, predatory-journal patterns, retraction tracking. Tier `moderate`. Last refresh 2026-09-30; next due 2026-10-30. Entries before 2026-10-11 were written while the skill was private and are kept as its research history.

## Current understanding

Settled: the evidence hierarchy (systematic review > RCT > cohort > case-control/cross-sectional > case series > mechanism) and the rule that observational and cross-sectional designs support association only. Effect sizes with CIs beat p-values. COI must be checked against affiliations, not just the disclosure box. A citation that does not resolve to the claimed authors/journal/DOI discredits the article regardless of the paper.

Reporting standards in force (as of 2026-09-30): CONSORT 2025 (30 items; new items on prespecification changes, harms, data sharing, intervention delivery, patient involvement) for RCTs, with its NI/equivalence, Outcomes and Harms extensions still on the 2010-era versions (NI/equivalence: Piaggio, JAMA 2012; 2025 revision under development); SPIRIT 2025 for protocols; PRISMA 2020 for systematic reviews; STROBE for observational studies; COREQ (32 items) and SRQR for qualitative interview/focus-group studies. Risk-of-bias tools: Cochrane RoB 2 for RCTs, ROBINS-I v2 (2025) for non-randomized studies. Certainty: GRADE; the GRADE Book is superseding the GRADE Handbook by end of 2026 and GRADErater automation is in testing.

Moving: research integrity. Paper-mill fraud is industrial in 2025-26; screening tools in use include Papermill Alarm (Clear Skies), the STM Integrity Hub, Pangram (AI-generated text), and Grounded AI (citation context); a 2025 ML screen flagged over 250k suspect cancer papers. AI content farms fabricate author lists while linking real papers. Retractions and corrections of load-bearing citations are common enough that a paper's key cited sources need a Retraction Watch check, not just the paper itself (seen 2026-09-02: a widely cited 2025 ChatGPT-and-learning meta-analysis was retracted; a widely cited 2025 AI-and-critical-thinking survey study was corrected). The Retraction Watch database has been queryable through the Crossref API since Jan 2025 (retractions comprehensive; corrections and expressions of concern not). NIH announced a ~$174M replication initiative in Sep 2026, including a PubMed "Linked Discoveries" retraction-aware view (not yet live).

Contested: how much weight single qualitative studies and small-N neuroimaging or social-psychology studies deserve in replication-crisis fields; the checklist gives them a lower prior and demands independent reproduction before "Solid".

Design note: the checklist itself is `references/methodology.md`, kept separate from `SKILL.md` so a refresh edits the checklist without touching the skill's instructions. Retrieval routes (which sites block which tools) are in `references/fetch-routes.md` and come from use, not from web research; they are logged in LEARNINGS.md.

## Open questions

- CONSORT 2025 extensions: as of 2026-09-30 only CONSORT-C/SPIRIT-C are 2025-aligned; Outcomes, Harms and NI/equivalence (under development since May 2025) are not. Re-check.
- COREQ/SRQR: no update as of 2026-09-30 (a 2026 QHR critique of COREQ, Buus et al., changes nothing). Re-check.
- GRADE Book: has the Handbook formally been retired? Still unannounced 2026-09-30; check usblog.gradeworkinggroup.org, since the main site's newsletter stopped in Dec 2024.
- PubMed Linked Discoveries (NIH, announced Sep 2026): once live, does it show retractions reliably enough to be a retraction-check route?
- Resolved 2026-09-30: Retraction Watch data is in the Crossref API (see R-20260930-1).

## Search plan

Four tracks; scope each query to the period since the last refresh and add the year.

Subject (reporting guidelines, bias tools, how papers go wrong):

- `CONSORT statement update <year>` and `CONSORT extension published <year>`
- `PRISMA OR STROBE OR SPIRIT reporting guideline revision <year>`
- `COREQ OR SRQR qualitative reporting guideline update <year>`
- `Cochrane RoB 2 OR ROBINS-I update <year>` and `GRADE Book GRADErater <year>`
- `paper mill detection <year>` and `AI-generated papers screening publishers <year>`
- `predatory journal new patterns <year>` and `publisher retraction scandal <year>`

Tooling (what already appraises papers):

- `path:SKILL.md critical appraisal` on GitHub code search; `https://registry.modelcontextprotocol.io/v0/servers?search=retraction` (and `search=pubmed`)
- The docs of the Crossref and Unpaywall interfaces the script calls

Practice (how people check a paper with a model):

- `LLM risk of bias RoB 2 <year>`; `AI assisted peer review what reviewers check <year>`

Testing (is a verdict right):

- `metascience replication findings <year>`: studies with a known outcome, to check verdicts against
- `LLM critical appraisal agreement with experts kappa <year>`

Best sources (primary first): EQUATOR Network (reporting guidelines index), consort-statement.org, prisma-statement.org, Cochrane Methods (RoB 2, ROBINS-I), gradeworkinggroup.org, Retraction Watch and its database, Crossref API (`api.crossref.org/works/<DOI>`, includes `update-to` for retractions/corrections), Unpaywall API (open-access location), COPE (publication ethics), STM Integrity Hub announcements, PubPeer. Sources that proved noisy: general news coverage of "AI is destroying science"; SEO listicles about predatory journals; "PRISMA 2026" pages on casrai.org, journalmetrics.org and editverse (no DOI, no journal). Productive: Retraction Watch monthly archives and weekend reads, EQUATOR "under development" pages, Crossref docs, and the query `LLM risk of bias RoB 2 <year>`.

## Findings log

Newest first. One entry per material finding; a quiet refresh gets one entry saying so.

### R-20270101-1 · 2027-01-01 · Papers cited for a product often test only a step of its reasoning; ERIC holds tests that the biomedical route misses (m 0.3)
- Summary: Willingham (2012) describes programs that cite sound papers for each step and none for the program itself (ch. 7), and asks for the claim as "if I do X, a Y chance of Z" first (ch. 5). Measured on seven product names not used while building: papers with a design word in title or abstract (random assignment, comparison group, review) that only ERIC returned were 111, against 13 that only Europe PMC returned. Not tested: whether a review written with the new paragraph comes out better. Not carried over: his "at least twenty per group" and "a practically important difference is always significant too".
- Sources: Daniel T. Willingham, When Can You Trust the Experts? (2012); https://eric.ed.gov/?api ; https://europepmc.org/RestfulWebService
- Magnitude: 0.3
- Applied: C-20270101-1

### R-20270101-2 · 2027-01-01 · An average over unlike designs ranks designs (m 0.2)
- Summary: Hattie grants that his ranking of influences mixes trials, before-and-after gains and correlational studies, that effects run larger for narrow outcomes, and that his robustness index counts size only; he asks readers not to use the ranking as a to-do list. Book reading, no measurement of ours.
- Sources: John Hattie, Visible Learning: The Sequel (2023), ch. 2
- Magnitude: 0.2
- Applied: C-20270101-1

### R-20261230-1 · 2026-12-30 · A recent drop may be reports still on their way; a rate needs the exposed as its base (m 0.2)
- Summary: monthly counts of New York City property deeds, read 30 days after each month ended, pointed the wrong way in 27 of 95 month-to-month changes; the same months compared at the same age, in 3 (measured for datawright's `late` command, its R-20261222-9). Schryvers, Bad Data (2020), ch. 4, shows with pedestrian deaths that a rate per resident and a rate per walk rank cities differently; book rule, not tested on our own appraisals.
- Sources: https://github.com/m4bwav/datawright (RESEARCH.md); the book.
- Magnitude: 0.2
- Applied: C-20261230-1

### R-20261225-1 · 2026-12-25 · A gain over a baseline the authors ran themselves (m 0.3)
- Summary: eight published model cards list 46 gains over a base model whose makers also published a score on the same test. All 46 beat the base as run by the authors; 6 beat the base as its makers scored it. One base listed at 0.00 scored 0.52 on 50 items when rerun in its default mode. Settings differ between the two sources, so a gap calls for a question, not a verdict.
- Sources: https://huggingface.co/collections/inclusionAI/uni-merge and the Qwen3.5 model cards; own rerun of 50 GSM8K items.

### R-20261218-1 · 2026-12-18 · NLM holds Scientific Reports out of MEDLINE/PMC (m 0.3)
- Summary: NLM stopped MEDLINE indexing and PMC archiving of new Scientific Reports content (last indexed papers 2026-09-15) while it re-evaluates the journal; reevaluations typically take 7-10 months; the publisher expects back-indexing. Affects the venue check and paper_meta's "No PMID" reading. Other tracks: CONSORT Harms/Outcomes/NI 2025 extensions still unpublished; GRADE Book replacement of the Handbook still not formally announced; LLM RoB 2 studies in 2026 (PLOS ONE o3 AC2 0.30; JMIR ChatGPT ~75% domain accuracy) keep agreement modest, so the checklist's human RoB judgment stands (testing: nothing new; tooling: nothing new).
- Sources: https://retractionwatch.com/2026/10/30/scientific-reports-pubmed-on-hold-national-library-medicine-evaluation/, https://ideas.repec.org/a/plo/pone00/0353155.html, https://www.jmir.org/2026/1/e84915
- Magnitude: 0.3
- Applied: C-20261218-1

### R-20261121-2 · 2026-11-21 · Outside-book sources confirmed before adoption
- Summary: TRIPOD+AI (Collins et al., BMJ 2024;385:e078378) is the 27-item reporting guideline for prediction models using regression or ML and supersedes TRIPOD 2015. Bassler et al. (JAMA 2010;303(12):1180-7) found trials stopped early for benefit report larger effects than non-truncated trials, independent of stopping rules, most in small trials. GRIM (Brown and Heathers, Soc Psychol Personal Sci 2017) checks that a mean of integer data is possible for its n. E-value not checked: dropped as outside this change.
- Sources: pubmed.ncbi.nlm.nih.gov/38626948; jamanetwork.com/journals/jama/article-abstract/185591; journals.sagepub.com/doi/abs/10.1177/1948550616673876 (checked 2026-11-21)
- Magnitude: 0.15
- Applied: C-20261121-1

### R-20261121-1 · 2026-11-21 · Books: charts (Few, Knaflic, Cairo) and reasoning (Silver, Pearl, Bergstrom and West, Wilson)
- Summary: Read for gaps. Adds named chart failures (truncated bars, cropped time axis, counts without denominators, percent vs points, bands without coverage, area and 3D distortion, dual axes, ecological claims, causal captions); PPV for test claims; out-of-sample validation for prediction models; the observed exposure range; collider selection and survivor-only nulls; justified adjustment sets; p-value reversal; narrowed comparisons; origin tracing for zombie numbers; fraud screens; NNT. Book rules, unverified.
- Sources: Few, Information Dashboard Design, 2006, ch. 3-5; Knaflic, Storytelling with Data, 2015, ch. 2, 4; Cairo, How Charts Lie, 2019, ch. 2-6; Silver, The Signal and the Noise, 2012, ch. 1, 5, 8; Pearl and Mackenzie, The Book of Why, 2018, ch. 4, 6, 9; Bergstrom and West, Calling Bullshit, 2020, ch. 3, 5, 9, 10; Wilson, How Medicine Works and When It Doesn't, 2023, ch. 6, 9
- Magnitude: 0.4 (checklist items added; not a scheduled check)
- Applied: C-20261121-1

### R-20261119-1 · 2026-11-19 · Book: Bad Science (Goldacre, 2008), trial tricks, bad stats, media
- Summary: Read for gaps. Adds: surrogate outcome and lab-to-life leaps; expectancy in uncontrolled pilots; completers-only analysis and ideal patients; clustering; a number mined from many comparisons when the source's summary says no change; natural frequencies; harms reported less prominently than benefits; publication bias, duplicate publication and the quality-effect gradient; commissioned formula and survey stories; regression to the mean for "it worked for me". Cautions: written before routine trial registration; funnel plots are weak below about ten studies; the quality gradient comes from one homeopathy analysis. Book rules, unverified on our own appraisals.
- Sources: Ben Goldacre, Bad Science, Fourth Estate, 2008, ch. 4-8, 11-14
- Magnitude: 0.2 (checklist items added; not a scheduled check)
- Applied: C-20261119-1

### R-20261118-1 · 2026-11-18 · Books: Philosophy of Pseudoscience (2013) and Dr. Golem (2005), testability, doubt tactics, replication fidelity
- Summary: Read for gaps. Adds: a therapy claim with no named measurable outcome, or one said to vanish under trial, is untestable as stated (Jerkert's chapter); the shared tactics of denial and paid doubt (outside-field experts, sponsor-funded counter-studies, both-sides and total-proof framing; Prothero's chapter); a disputed replication can differ in population, prior treatment, dose, route or duration (the vitamin C trials), and testimony cannot judge a population-level link (Dr. Golem conclusion). Not adopted: a pseudoscience label from demarcation criteria (the book's own authors find no single criterion). Book rules, unverified on our own appraisals.
- Sources: Pigliucci and Boudry (eds.), Philosophy of Pseudoscience, 2013, ch. 16 and 18; Collins and Pinch, Dr. Golem: How to Think About Medicine, 2005, ch. 4 and Conclusion
- Magnitude: 0.2 (checklist items added; not a scheduled check)
- Applied: C-20261118-1

### R-20261114-1 · 2026-11-14 · Book: The Demon-Haunted World (1995), baloney detection kit and fallacy list
- Summary: Read for gaps. Adds: list rival explanations and what would knock each out; a claim saved after a failed test by an excuse found afterwards is special pleading; absence of evidence is not evidence of absence; counting hits and forgetting misses is selection. Already covered: correlation vs causation, post hoc, small numbers, suppressed evidence, interests behind a claim. Not adopted: Occam's razor and the authority point, which give no checkable step. Book rules, unverified.
- Sources: Sagan, The Demon-Haunted World: Science as a Candle in the Dark, 1995, ch. 10, 12
- Magnitude: 0.2 (checklist items added; not a scheduled check)
- Applied: C-20261114-1

### R-20261113-1 · 2026-11-13 · Book: The Craft of Research (3rd ed., 2008), argument and evidence tests
- Summary: Read for gaps. Adds: claims carry a scope (causes, may be a factor, correlates in some groups) and a role (main point, concession, view reported to refute) that reporting can lose; quantity words may hide a missing number; a general principle joining reason to claim can be tested five ways; a sound argument names and answers its strongest objection; reread a source before correcting it. Rejected: peer review, press and citation counts as reliability signs (the book itself concedes peer review misses errors). Book rules, unverified.
- Sources: Booth, Colomb, Williams, The Craft of Research, 3rd ed., University of Chicago Press, 2008, ch. 4, 6, 8, 9, 10, 11
- Magnitude: 0.35 (checklist items added; not a scheduled check)
- Applied: C-20261113-1

### R-20260930-2 · 2026-09-30 · Checklist gap: equivalence declared from P > 0.05, and sponsored-trial comparator design
- Summary: Appraising SWITCH (Harrold et al., BJN 2026) showed methodology.md had no equivalence/non-inferiority check. The paper defined equivalence as a non-significant P value with no margin; against the implied 1.5 kg margin from its own power calculation, the primary 90% CI (−0.2 to 2.4 kg) and the MI analysis (−0.1 to 1.7) both fail. Also no item on comparator choice in sponsored trials (habitual users randomised to continue vs quit), headline timepoints added by amendment, or "no harm" claims read off a small subsample. Found in use, not on the web.
- Sources: https://doi.org/10.1017/S0007114526108150; Piaggio et al., JAMA 2012 (CONSORT NI/equivalence extension)
- Magnitude: 0.4 (checklist items added; not counted as the scheduled check)
- Applied: in the version kept privately before 0.1.0

### R-20260930-1 · 2026-09-30 · Scheduled refresh (m 0.25)
- Summary: (a) Retraction Watch data sits in the Crossref REST API since Jan 2025 (`update-type:retraction`, `update-to`, source field) and as a daily CC BY CSV on GitLab; Crossref calls retractions comprehensive, corrections and expressions of concern not. (b) CONSORT/SPIRIT NI-equivalence extensions registered on EQUATOR as under development (May 2025); only CONSORT-C/SPIRIT-C are 2025-aligned so far; Outcomes, Harms and NI/equivalence remain 2010-era. (c) NIH ~$174M five-year replication initiative (Sep 2026) plus PubMed "Linked Discoveries", an AI-assisted view of related papers and retractions, not yet live. (d) RoB2-Evaluator preprint (LLM on RoB 2, 10 RCTs, κ 0.93, domain 2 unstable): tooling note only. (e) Science of the Total Environment: 165 retractions in 2026, delisted from Web of Science Nov 2025; Retraction Watch DB past 67k; Hijacked Journal Checker 450+ entries. (f) "PRISMA 2026" pages on casrai.org / journalmetrics.org are uncited SEO; PRISMA 2020 stands. No COREQ/SRQR update; GRADE Handbook retirement still unannounced.
- Sources: https://www.crossref.org/documentation/retrieve-metadata/retraction-watch/, https://gitlab.com/crossref/retraction-watch-data, https://www.equator-network.org/library/reporting-guidelines-under-development/, https://www.insidehighered.com/news/government/science-research-policy/2026/09/28/nih-launches-174m-replicability-reproducibility, https://commonfund.nih.gov/replication-initiative, https://www.medrxiv.org/content/10.64898/2026.09.22.26363693v1.full, https://retractionwatch.com/2026/09/22/elsevier-journal-retracts-100-papers-for-authorship-issues-editor-conflicts-of-interest/
- Magnitude: 0.25
- Applied: in the version kept privately before 0.1.0

### R-20260902-1 · 2026-09-02 · Checklist gaps exposed by first qualitative-study appraisal
- Summary: Appraising Farhat 2026 (Applied Cognitive Psychology, 45 semi-structured interviews) showed `methodology.md` had no qualitative branch (no COREQ/SRQR items: single-coder risk, reflexivity, saturation, selection on the exposure, self-reported perception vs measured outcome), no check for sample recycling across an author's recent papers (a Dec 2025 teaching case by the same author used 40 interviews from the same demographic), and no check on whether a paper's load-bearing citations have been retracted or corrected (two of this paper's key sources had been). These are checklist additions found in use, not web findings.
- Sources: https://api.crossref.org/works/10.1002/acp.70205, https://api.crossref.org/works/10.1177/20438869251397953, https://www.nature.com/articles/s41599-025-04787-y (retracted meta-analysis), https://doi.org/10.3390/soc15090252 (correction notice)
- Magnitude: 0.4 (checklist items added; not counted as a scheduled check)
- Applied: in the version kept privately before 0.1.0

### R-20260831-1 · 2026-08-31 · Initial baseline (migrated from state.json)
- Summary: Methodology v2026-08-31.1 written from web research on the current state of appraisal standards: CONSORT 2025 statement (BMJ/Lancet/Nature Medicine, April 2025); GRADE Book transition and GRADErater; ROBINS-I v2 (2025); Cochrane Methods Report 2025; the 2025-26 paper-mill detection landscape (Clear Skies Papermill Alarm, STM Integrity Hub, Pangram, Grounded AI). First check interval set to 30 days.
- Sources: consort-statement.org (CONSORT 2025), gradeworkinggroup.org, methods.cochrane.org (ROBINS-I v2, Methods Report 2025), clear-skies.com, stm-assoc.org (Integrity Hub)
- Magnitude: n/a (initial)
- Applied: in the version kept privately before 0.1.0

### R-20261217-1 · 2026-12-17 · Reporting completeness of clinical trials evaluating LLM interventions (BMJ); p-hacking and publication bias (arXiv 2609.05372)
- Summary: LLM-intervention trials often miss CONSORT-AI and SPIRIT-AI items: check those for any trial of an AI tool. Large p-value-moving p-hacking always worsens publication bias; small moves can reduce it under strong selection.
- Track: subject
- Sources: https://doi.org/10.1136/bmj-2026-100855
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-keepers.json)

### R-20261218-4 · 2026-12-18 · Inference after coding agents
- Summary: Frontier coding agents told to find a compelling result reported significant p-values on zero-effect data 54-98% of the time, a new form of post-selection inference. For science-study-evaluator: when a paper says analyses were done or chosen by an AI agent, treat it like undisclosed analytic flexibility and ask for preregistration or a replay/subsample check.
- Track: subject
- Sources: https://arxiv.org/abs/2611.23174
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)

### R-20261218-2 · 2026-12-18 · Correcting bias in the meta-analysis of correlations
- Summary: Because a correlation's standard error depends on its size, inverse-variance weighted meta-analyses of raw correlations are biased even with no publication bias, with practical effects at typical psychology sample sizes (n of about 86). Fisher's z reduces it; a new small-sample adjustment makes the rest trivial. For science-study-evaluator: when a meta-analysis pools raw r values, flag the bias and check whether it used Fisher's z.
- Track: subject
- Sources: https://doi.org/10.1037/met0000662
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)

### R-20261218-3 · 2026-12-18 · Zombie trials are often monocentric and cluster within fabricated evidence “factories”: a cohort study
- Summary: Of 236 retracted RCTs with confirmed data fabrication, 83.5% came from authors with a history of repeated misconduct; the trials cluster in co-author networks and are often single-centre. For science-study-evaluator: for a single-centre RCT with a striking effect, look up the authors in the Retraction Watch database before trusting it.
- Track: subject
- Sources: https://doi.org/10.64898/2026.07.23.26357975
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)

### R-20261219-1 · 2026-12-19 · PaperMole: LLM-assisted data extraction and quality appraisal for systematic reviews
- Summary: Open tool: PDFs in, one spreadsheet row per study with user-defined extraction fields and scores against PRISMA, CLAIM and QUADAS-2. For the evaluator: a reference design for batch appraisal against reporting checklists.
- Track: subject
- Sources: https://doi.org/10.5281/zenodo.21808119
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b2-keepers.json)

### R-20261219-2 · 2026-12-19 · Non-convergence in medical meta analysis: evidence suggestive of a replication crisis
- Summary: Argues, with examples, that cumulative meta-analyses often fail to converge on a stable effect as studies are added. For the evaluator: a pooled estimate is not settled truth; check whether cumulative estimates have stabilised.
- Track: subject
- Sources: https://doi.org/10.1007/s11229-026-05852-y
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b2-keepers.json)
