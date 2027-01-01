# Search sources & leads

Durable "where to look" knowledge for the routine. This file rarely changes;
trial *state* lives in `data/trials.json`, not here. Work through the registries
top-to-bottom each run, then chase the named leads.

> **This is a starting checklist, not a boundary.** Every run should *also* do
> fresh, open-ended web search beyond this list — new trials, drugs,
> investigators and announcements appear all the time. The list only guarantees
> the essentials (especially DRKS for Germany) are never skipped. Found a useful
> new durable source? Add it here.

Scope reminder: **ME/CFS · drug/pharmacological · at least one site in Germany ·
open for enrollment** (incl. *planned / not yet recruiting*). Prioritise anything
linked to **Klaus Wirth** or **Carmen Scheibenbogen**.

> **Post-COVID counts — search it explicitly.** "ME/CFS" here **includes
> post-COVID / post-infectious ME/CFS** (see ROUTINE.md). Many relevant German
> drug trials are registered and announced under **"Post-COVID-Syndrom" / "Long
> COVID" / "Post-Acute COVID-19 (PASC)"**, *not* "ME/CFS" — and run out of
> infectiology/pneumology/psychiatry departments or national platforms rather than
> the Charité Fatigue Centrum. A query on ME/CFS terms alone will miss them. So
> every run must **also** search the post-COVID condition terms and the NAPKON/NUM
> platform (§3a below). A post-COVID **drug** trial at a German site that enrolls
> the fatigue/PEM/orthostatic ME/CFS-overlapping population (e.g. by Bell score) is
> **in scope**. Purely observational or purely cognitive/psychiatric Long-COVID
> studies with no drug are *out* (note as a lead only if borderline).

---

## 1. Trial registries (check every run)

| Priority | Registry | Why | Search entry point |
|---|---|---|---|
| ★★★ | **DRKS — Deutsches Register Klinischer Studien** | The German national register. Best coverage of Germany-only trials. | https://drks.de/search/de — search `ME/CFS`, `chronisches Fatigue-Syndrom`, `myalgische Enzephalomyelitis`, `post-exertional`, **AND the post-COVID terms `Post-COVID-Syndrom`, `Long COVID`, `Post-COVID`, `PASC`** (then check each hit for a drug intervention + ME/CFS-overlapping eligibility), plus drug names below. Filter recruitment status = *recruiting*. |
| ★★★ | **ClinicalTrials.gov** | Largest register; many German sites list here. | https://clinicaltrials.gov/search?cond=ME%2FCFS&country=Germany&aggFilters=status:rec — **also run `cond=Post-COVID Syndrome` and `cond=Long COVID` with `country=Germany`** — and query by intervention (e.g. `MDC002`, `vidofludimus`) and by investigator (`Scheibenbogen`, `Vehreschild`). |
| ★★ | **CTIS — EU Clinical Trials Information System** (EMA) | Mandatory portal for new EU drug trials since 2022; replaced EudraCT/EU-CTR. **This is where post-COVID drug RCTs like RAPID_REVIVE (2024-511628-16-00) live** — they often never appear under an "ME/CFS" condition label. | The public search UI (https://euclinicaltrials.eu/) is an unfetchable JS SPA — instead hit the **public retrieve JSON API directly**: `https://euclinicaltrials.eu/ctis-public-api/retrieve/<ctNumber>` (e.g. `.../retrieve/2024-511628-16-00`) returns `ctStatus` ("Recruiting", "Authorised", "Ended", etc.) and site data as plain JSON — reliable, no headless browser needed. **Keyword search also works as JSON:** `POST https://euclinicaltrials.eu/ctis-public-api/search` with `{"pagination":{"page":1,"size":50},"sort":{"property":"decisionDate","direction":"DESC"},"searchCriteria":{"containAny":"myalgic, chronic fatigue syndrome, post-covid, long covid, ME/CFS"}}` — newest decisions first; found the PAIS-AriSE authorisation on 2026-12-25, before ClinicalTrials.gov was updated. Run it every time. Filter country = Germany; run **both** condition = `ME/CFS` **and** condition = `Post-COVID` / `Long COVID` / `PASC`. |
| ★★ | **WHO ICTRP** | Meta-search across national registries; catches anything missed above. | https://trialsearch.who.int/ — query condition + `Germany`. |

> **Run the DRKS and ICTRP keyword searches in a browser (added 2027-01-01).** Plain
> requests return only the empty form. With Playwright: open https://drks.de/search/de,
> fill the search box, press Enter, sort by `Registrierungsdatum`, set 100 per page;
> for ICTRP fill `TextBox1` and click `Button1`. Search DRKS for `ME/CFS` and `Long COVID`
> every run (`Post-COVID-Syndrom` and `post-exertional` match thousands of unrelated
> records). Skipping this hid DRKS00042119 (semaglutide) from 2026-12-08 to 2027-01-01.

Status vocabulary to record is defined in `../ROUTINE.md`. "Open for enrollment"
= **recruiting** or **enrolling by invitation** only.

---

## 2. Named leads — Klaus Wirth (priority: HIGH)

- **Mitodicure GmbH** — Wirth is CSO / Managing Director (since 2022; ex-Sanofi).
  - Lead candidate **MDC002**: orally applicable small molecule that stimulates
    the Na⁺/K⁺-pump and the Na⁺/Ca²⁺ exchanger (NCX) in skeletal muscle; target
    indication ME/CFS and post-acute infection syndromes / PEM.
  - Status as of early 2026: **clinical trials in planning** — not yet recruiting.
    This is the key trigger to watch: flag the moment a Phase 1 opens, especially
    a German site.
  - Sources to recheck: https://mitodicure.com/ and https://mitodicure.com/about-us/
    - **2026-12-23:** the site serves unrelated online-shop pages to browser user
      agents (and WebFetch), but the original pages to a plain `curl` request
      (possibly compromised). Check that a page really is Mitodicure's before citing
      it, and test a browser user agent before calling the site restored.
    - **2026-12-31:** every page now shows only a "Hier entsteht eine neue Homepage"
      (under construction) placeholder, to all user agents. Shop pages gone.
- Wirth publishes the ME/CFS skeletal-muscle / vascular pathomechanism work
  jointly with Scheibenbogen — a new paper often precedes trial news. Check
  PubMed: `Wirth K AND (ME/CFS OR chronic fatigue)`.

---

## 3. Named leads — Carmen Scheibenbogen (priority: HIGH)

- **Charité Fatigue Centrum (CFC), Berlin** — Institute of Medical Immunology.
  - Clinical-research listing (trials + recruitment): https://cfc.charite.de/en/clinical_research/
  - Known / recent trial programmes to verify each run:
    - **Immunoadsorption (IA)** in autoantibody-positive post-infectious ME/CFS —
      e.g. observational study **NCT07529197**; "Trial RIA" (repeat IA):
      https://cfc.charite.de/en/clinical_research/nksg/trial_ria/
    - **BC007 / rovunaptabin** (Berlin Cures) — aptamer neutralising GPCR
      autoantibodies.
    - Watch also for low-dose naltrexone, daratumumab, efgartigimod or other
      autoantibody-targeting agents her group discusses.
  - Munich Chronic Fatigue Center for Young People (paediatric ME/CFS) often
    co-recruits — relevant if a trial includes adolescents.
  - **Watch item (not yet a trial entry): "AIM-ME"** — an anti-CD38 antibody
    (daratumumab-class) Phase II RCT shown as planned, alongside PIONEER_PAIS,
    on Scheibenbogen's Feb 2026 TMF conference slide deck
    (https://www.tmf-ev.de/sites/default/files/2026-02/S3_04_Scheibenbogen_Therapiestudien.pdf,
    slide 18) under the Charité NKSG programme — follows a completed open-label
    daratumumab pilot (EudraCT 2022-000281-18, 10 patients, Frontiers in
    Medicine 2025, 6/10 improved). Not yet in any registry (checked NCT/DRKS/
    CTIS) and not on Charité's live NKSG trial-listing page
    (cfc.charite.de/en/clinical_research/nksg/) as of 2026-09-15 — a conference
    slide isn't a registry entry or dedicated trial page, so don't add to
    `data/trials.json` until it registers or gets its own Charité page. Check
    each run. **Don't confuse with** the unrelated, already-recruiting Bergen/
    Norway daratumumab RCT (Fluge/Mella, Haukeland University Hospital,
    contact oystein.fluge@helse-bergen.no) — confirmed via its EU CTIS record
    (`2024-520094-13-00`, ctStatus "Authorised", started 2025-06-11) to be
    Norway-only, no German site — no German connection.
  - **Watch item (not yet a trial entry): "TAME"** — an open-label follow-up
    study giving **tafasitamab** to the ~38 participants of PIONEER_PAIS
    (NCT07724834) after they complete that trial, led by the same PIs
    (Scheibenbogen / Judith Bellmann-Strobl), funded under the ME/CFS Research
    Foundation's 2026 funding round (one of 7 projects, ~€2.4M total) and due
    to start "this summer" (2026):
    https://mecfs-research.org/en/news-researchfunding-projects2026/ — this is
    a grant-announcement page only (not acceptable as sole source per
    ROUTINE.md), no registry ID (checked NCT/DRKS/CTIS for "tafasitamab") and
    no dedicated Charité trial page found as of 2026-09-15. Check each run for
    registration or a Charité subpage.
    - **2026-12-30:** funder's project page gives funding period Sep 2026–Dec 2029:
      https://mrr.mecfs-research.org/en/projects/tame — still a lead only.
  - **Semaglutide (SemaMECFS)** — former watch item, now a trial entry:
    **DRKS00042119** (registered 2026-12-08, recruiting, Charité). Check its DRKS
    status each run.
  - **Watch item (unpublished result): IA-PACS-CFS** (NCT05710770, completed) —
    Charité's sham-controlled immunoadsorption trial in ME/CFS (44 vs 22). A slide
    marked "first preliminary results" in Scheibenbogen's 2026 conference deck says
    the primary endpoint was **not met** (no significant difference in Chalder
    Fatigue Scale 60 days after treatment; subgroup analyses pending):
    https://mecfs-research.org/wp-content/uploads/2026/06/47_Carmen-Scheibenbogen_Presentation_Conference-2026_DE.pdf
    (slide 11). No paper or preprint found as of 2026-12-29. Add to
    `data/papers.json` and the treatment board only once published.

---

## 3a. Post-COVID drug-trial platforms & centers (the gap that hid RAPID_REVIVE)

Post-COVID/Long-COVID **drug** trials in Germany are often run by national
platforms or by infectiology/pneumology departments — not the Fatigue Centrum —
and registered under a post-COVID label. Check these every run:

- **NAPKON / Netzwerk Universitätsmedizin (NUM)** — the federal university-medicine
  post-COVID research network and its adaptive platform trials.
  - https://www.netzwerk-universitaetsmedizin.de/ and https://napkon.de/
  - **RAPID** platform (Randomized Adaptive assessment of Post-covID syndrome
    treatments); first arm **RAPID_REVIVE** = vidofludimus calcium / IMU-838,
    sponsor Goethe University Frankfurt (Prof. **Maria Vehreschild**), 11 German
    sites incl. **Charité Berlin** — CTIS `2024-511628-16-00`, protocol
    PMC12366011. Watch for new RAPID arms (each is a new drug appendix).
- **BMBF / Goethe-Uni & other university-clinic post-COVID studies** — university
  hospital "Probanden gesucht" / study pages list recruiting trials that never hit
  an ME/CFS query, e.g. Frankfurt (unimedizin-ffm.de), Tübingen, Charité pneumology
  (Witzenrath). Scan these for drug interventions.
- **Lungeninformationsdienst — klinische Studien** (Helmholtz Munich) — curated list
  of recruiting SARS-CoV-2 / post-COVID trials with eligibility:
  https://www.lungeninformationsdienst.de/klinische-studien/aktuelle-klinische-studien/sars-cov-2-covid-19

> Triage rule: for each post-COVID hit, keep it only if it has a **drug/
> pharmacological intervention** AND eligibility that captures the ME/CFS-overlapping
> phenotype (fatigue/PEM/orthostatic, often a **Bell score** cutoff). Confirm via the
> registry (CTIS/DRKS/NCT) or the protocol, then record. Observational-only or
> purely cognitive/psychiatric Long-COVID studies → lead/skip, not a trial entry.

## 4. Secondary / news sources (catch announcements before registration)

- **#MEAction / Deutsche Gesellschaft für ME/CFS** — https://www.mecfs.de/ (news, studies)
- **Health Rising** — https://www.healthrising.org/ (covers Wirth/Scheibenbogen trials in depth)
- **The Sick Times** — https://thesicktimes.org/
- **APTA Therapeutics (BC007/rovunaptabin) news page** — https://aptatherapeutics.com/news-update/
  — the only confirmed new trial as of 2026-09-15 is an investigator-initiated
  study with CIBIT (Coimbra, Portugal) agreed Dec 2025 — no German site. An Apr
  2026 item mentions a Fraunhofer SCAI patient-recruitment collaboration, and a
  Mar 2026 RiffReporter piece (riffreporter.de) references a possible new German
  trial "later in 2026" (Erlangen mentioned) — neither gives a registry ID or
  dedicated trial page. Watch this page for a German BC007 trial announcement.
- **ME/CFS Research Foundation funding pages** (mecfs-research.org/en/) — announces
  German ME/CFS grants (e.g. the 2026 round funding "TAME", see §3 above) before
  they reach a registry; grant pages alone are *leads only*, never sole confirmation.
- **BMFTR "Nationale Dekade gegen Postinfektiöse Erkrankungen"** — 500M EUR/2026-2036;
  first funding call for clinical-trial projects opened 2026-06-01, applications
  due 2026-09-02 (bmftr.bund.de). Individual project awardees still unannounced as
  of 2026-09-15 — check after the application deadline for named awards.
  A further BMFTR call for **early (pre-Phase III) clinical studies** (repurposed and
  novel drugs, children/adolescents) was announced by TU Dresden on 2026-12-04;
  proposals due 2027-02-25. No named projects yet.
- PubMed new-publication alerts for both investigators (often precede trials).

> News sources are *leads only*. Never enter a trial into `data/trials.json` on
> the strength of a blog post — confirm it against a registry or the
> institution's own clinical-research page first, and cite that as `registry`/`links`.

---

## 5. Reusable search queries

Drug / intervention names worth querying directly each run:
`MDC002`, `Mitodicure`, `BC007`, `rovunaptabin`, `immunoadsorption ME/CFS`,
`low-dose naltrexone ME/CFS`, `daratumumab ME/CFS`, `efgartigimod fatigue`,
`vidofludimus post-COVID`, `IMU-838 post-COVID`.

General queries:
`ME/CFS clinical trial Germany recruiting`,
`chronisches Fatigue-Syndrom Studie Teilnehmer gesucht`,
`myalgische Enzephalomyelitis Arzneimittelstudie`,
`Scheibenbogen Studie rekrutiert`, `Wirth MDC002 Phase 1`.

Post-COVID queries (run these too — they surface drug trials that ME/CFS terms miss):
`Post-COVID-Syndrom Arzneimittelstudie Deutschland rekrutiert`,
`Long COVID drug trial Germany recruiting`, `Post-COVID Medikamentenstudie Teilnehmer gesucht`,
`NAPKON RAPID Post-COVID trial`, `Netzwerk Universitätsmedizin Post-COVID Studie`,
`post-COVID fatigue Bell score trial Germany`.

---

## 6. Literature / papers (broad — NOT Germany-restricted)

For the **papers track**: notable new ME/CFS research (pathomechanism, biomarkers,
drug targets, treatment / trial results, genetics), prioritising Wirth &
Scheibenbogen but worldwide. Target roughly the **last 3 months / since `last_check`**.

| Source | Entry point |
|---|---|
| **PubMed** | https://pubmed.ncbi.nlm.nih.gov/ — e.g. `("myalgic encephalomyelitis"[Title/Abstract] OR "chronic fatigue syndrome"[Title/Abstract]) AND 2026[pdat]`; author searches `Scheibenbogen C[Author]`, `Wirth K[Author]`. |
| **Europe PMC** | https://europepmc.org/ — same queries, includes preprints. |
| **medRxiv / bioRxiv** | https://www.medrxiv.org/ , https://www.biorxiv.org/ — search `ME/CFS`, `post-exertional malaise`; catches results months before journal publication. |
| **Google Scholar** | https://scholar.google.com/ — sort by date for `ME/CFS` + mechanism/biomarker/treatment terms. |

Journals that frequently publish relevant ME/CFS work: *Nature Communications*,
*Cell Reports Medicine*, *Nature Genetics*, *Journal of Translational Medicine*,
*Brain Behavior and Immunity*, *Frontiers in Immunology/Neurology*,
*Journal of Clinical Medicine*. Big recurring efforts to watch: **DecodeME**
(genetics), micro-clot / endothelial work, mitochondrial / skeletal-muscle studies.

> Same rule as trials: blogs/news (Health Rising, The Sick Times) are *leads only*.
> A paper enters `data/papers.json` only after confirmation via its **DOI /
> journal / preprint page**.

Useful paper queries:
`Scheibenbogen ME/CFS 2026`, `Wirth ME/CFS skeletal muscle`, `ME/CFS autoantibody 2026`,
`ME/CFS biomarker 2026`, `post-exertional malaise mechanism`, `DecodeME GWAS`,
`long COVID ME/CFS mitochondria`.
