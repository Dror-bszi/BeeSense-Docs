# Agent brief: what Dr. Dan Vilenchik expects in the Preliminary Report (PRE)

## Terminology (read first)

| Term | Meaning | Status for BeeSense |
|---|---|---|
| **PDR** | Preliminary Design Review, the short early proposal (`BeeSense/docs/pdr-2027-165.docx`) | **Already written, submitted and revised.** Do not edit it. Use it only as a source. |
| **PRE** | Preliminary Report (Hebrew: דו"ח מכין), file prefix `pre-` (`BeeSense/docs/pre-2027-165.docx`) | **The document we are writing now.** Everything in this brief is about the PRE. |

The PRE builds on the PDR. It must show what changed and what was achieved **since the PDR**. It is not a copy of the PDR.

Read this brief before editing the PRE, together with:
- `BeeSense/docs/pre-report-plan.md`: PRE structure, chapters and grading form.
- `BeeSense/docs/PDR-revision-response.md`: what Dan asked to change in the PDR. Those fixes must still be true in the PRE.

## Where these insights come from (and their limits)

- **PlayAble's PRE** (`pre-2027-098`, same supervisor, submitted 06.12.2026), in
  `Final Project\דוח מכין - Preliminary Report\`. The files contain **no Word comments and no tracked changes**. Dan's actual comments were not saved, so the insights come from **comparing versions**:
  `(for comments)` → `(1)` → `(after Dan comments 01.12)` → `(after Dan comments 01.12) - fixed` = `pre-2027-098.docx` (final).
  The key step is `(1)` → `(after Dan comments 01.12)`. That is what changed because of Dan's comments on their PRE.
- **Dan's review of the BeeSense PDR** (`BeeSense/BeeSense_PDR_Editing_Suggestions.md`, 26.10.2026). It shows his priorities in his own words.
- The two JPGs in that folder are hardware photos (camera cable, Camera Module 3). They contain no feedback.
- `pre-2027-098-HE.docx` and `דוח מכין - עותק עזר בעברית (להערות).docx` hold the same text: a Hebrew helper translation of an early PRE draft.

**Caveat:** "Dan asked for X" below means that X appeared in PlayAble's PRE after his comments and fits his style in the PDR review. This is inference, not a quote.

---

## The 10 principles

### 1. Separate what is done from what is planned
This was the largest change after Dan's comments. PlayAble renamed section 4.9 from "Feasibility – the Proof of Concept" to **"Feasibility and Progress since the PDR"** and added a **progress table**: `Item | Status | Result`.
- Status values: `Done, measured` / `Done` / `Done, not yet tested with …` / `Found` / `Planned (Stage N)`.
- Every "Done" row has a **measured number**, for example `117 → 48 ms per frame; 8.9 → 19.6 fps`.
- The key result also went into both abstracts: "Since the PDR we cut … from 375 to 116 ms".
- Tense follows reality: "The PoC **uses**" became "**used**", and "we **will** benchmark" became "we **compared**" once the comparison had been done.

**For BeeSense:** the PRE needs this table, with measured results since the PDR (piezo bench test, current draw, HX711 weighing, ESP-NOW link, go/no-go gate). Never write "Done" without a number or evidence. Anything not yet measured is "Planned".

### 2. Report numbers honestly, including bad ones
- PlayAble stated that their measurements were taken on a Pi that overheated (85 °C) and throttled, and that the system still ran at 21 fps, below the 30 fps target.
- In the final version they added that the measured time **excludes** the wait for the first frame. With that wait included the p95 is about 180 ms, **above** the target. They then explained why this still justifies the 30 fps requirement.
- A negative finding (overheating) appears as a "Found" row in the progress table and as a new row in the risk table.

**For BeeSense:** do not polish numbers. A negative finding goes in three places: the progress table, the risk table, and the plan to fix it.

### 3. Measure end to end, against a baseline
In version `(1)` the latency target was software time only (code timestamps). After Dan's comments this was **replaced**:
- The main measurement is **end to end** (slow-motion video of the patient and the screen together).
- The target is the **added delay over a reference**: the same button pressed on a normal controller. Part of the total delay comes from parts outside the team's control.
- Per-stage software timings stayed, but only "to show where the time goes".
- They also measured the controller connected directly to the console, to show that the device itself adds no delay.
- In the final version they explained why they chose this definition and kept the full metric (t5 − t0) as well, so the PDR's promise is not lost.

This matches item 26 of Dan's PDR review for BeeSense (baselines: weight-only / acoustic-only / fused; scheduled-only vs. +event).
**For BeeSense:** every performance metric in the PRE needs:
- a measurement of the whole system, not only one part;
- a simple baseline to compare against;
- a split between what is under our control and what is not;
- if a definition changes from the PDR, the reason, plus the old metric still reported.

### 4. Separate the technical output from what the user concludes
After the comments, PlayAble split "repetition count" into three separate outputs:
1. **Button press:** a game input. It says nothing about movement quality.
2. **Valid repetition:** counted only under exact conditions (reaches ≥ kfull of the calibrated range, returns below the threshold, trunk compensation < 10°).
3. **ROM:** range of motion of each repetition.

Their tests now include sets with **deliberately** partial and compensated repetitions, and require that ≥ 90% of those are not counted as valid.

This is the same principle as "monitoring system ≠ biological prediction claim" and "swarm preparation ≠ departure" in Dan's BeeSense PDR review.
**For BeeSense:** for every claim, ask: what exactly is measured, and what will the user conclude from it? If those differ, separate them, and give each its own definition and test. Include hard cases built on purpose.

### 5. Work through failure modes completely
In version `(1)` the report said only "release on tracking loss". After the comments it covered **four explicit cases** (patient leaves frame, camera disconnected, process frozen, process crashed), each tested 10 times.
- They noticed that the safety mechanism ran **inside the same process** that could crash. So they added a watchdog in a separate process, a systemd restart, and correct exit codes.
- A new risk row was added ("Detection process freezes or crashes while a button is held"), with its impact raised to High and a mitigation.
- In the final version they saw a thin margin (246 ms measured vs. a 250 ms target) and decided to cut the timeout to 100 ms "for margin".

**For BeeSense:** list the failures: node down, gateway without cellular signal, empty battery, lost packet, clock drift, disconnected sensor. For each one, state:
- what happens;
- who detects it;
- how the system recovers;
- which test covers it.

When a result is close to its target, plan a margin.

### 6. The same numbers everywhere
Each target appears **with the same wording and value** in the abstracts, Table I (Objectives), Table II (Spec), the test table (Section 6) and the text.
Most of PlayAble's final fixes were of this kind. "Latency" became "added delay … over a controller press" in the abstract too, and "full movement-to-screen time" was added everywhere it applies.
Their Spec table states: "The measurable lines are checked by the tests in Section 6 (Table XI)".

**For BeeSense:** after changing any number or definition, search all its occurrences: Hebrew abstract, English abstract, tables, tests, risks, assumptions. Update every one. Also renumber tables and figures, fix cross-references, and refresh the table of contents.

### 7. Freeze targets before the final test
"These targets refine those proposed in the PDR. They will be reviewed with the therapists at the end of Stage 1 and then **frozen before the pilot**." Also: "We tune the thresholds on the first trials and then fix them" (held-out trials).
This matches items 9 and 26 of the BeeSense PDR review ("freeze it before final testing").
**For BeeSense:** for every threshold or target, state who sets it, when, and when it is frozen. Keep tuning data separate from test data.

### 8. Every new feature must reach every chapter
After the comments PlayAble added three features: a cloud therapist site (reachable from anywhere, even when the device is off), a patient dashboard on the device, and sync that tolerates being offline. Each feature got:
- a block in the diagram (new colour: cloud) and a row in the blocks table;
- a measurable target (report available ≤ 5 min after the session) and a test;
- the consequences that follow from it:
  - privacy: patient code only, encryption, row-level security;
  - ethics (Helsinki) committee approval;
  - the risk "hospital does not allow cloud", with a fallback;
  - a budget line, even at 0 ₪ (free tier);
- scope limits: "used only in supervised sessions … home use is outside the scope (the long-term goal)".

**For BeeSense:** each capability must appear in the block, spec, test, risk, budget, scope and "Not included" sections. If it appears in only one place, the work is not finished.

### 9. Promise only what the project can prove
- "Forward reach" was **removed** from scope with a technical reason: a frontal camera cannot tell it apart from elbow flexion. It was moved to later work.
- "We do not study clinical outcomes, long-term adherence or home use; these are left for future work."
- Wording became plainer. "is exactly what Sections 4.3–4.5 are designed to handle" became "We deal with its weaknesses in Sections 4.3–4.5". The word "honestly" was removed.
- Instrument accuracy became realistic: "Goniometer (±1°)" became "1° resolution, typical error ±5°".

**For BeeSense:** remove any claim that will not be tested in the project, or mark it as research or future work. Give the real accuracy of each instrument, not its resolution. Avoid "honest", "exactly" and "proven" without evidence.

### 10. Concrete engineering detail
- A **Hardware connections** paragraph was added: which port, which cable, which supply, what connects through what. The department procedure asks for board design down to pin level, and for BeeSense this matters even more.
- A model comparison table (`Advantages | Disadvantages | Fit for project`) was added to the literature review.
- Matching window (±0.5 s), amount of rest data (≥ 30 min per movement) and instrument details (240 fps, "real rate from metadata") became explicit.
- An internal metric was added: "Delay inside the device p95 ≤ 20 ms".

**For BeeSense:** turn every "about", "fixed window" or "enough" into a number with units. Every test needs a method, the equipment, the equipment's accuracy, the sample size, and an acceptance criterion.

---

## Checklist before sending the PRE to Dan

- [ ] There is a **Progress since the PDR** table with Done/Planned status, and every "Done" row has a measured number.
- [ ] Both abstracts (Hebrew and English) include at least one result measured since the PDR, plus the main targets **with the same numbers** as the tables.
- [ ] Every measurable line in the Spec table is checked in the test table, referenced by table number.
- [ ] Every performance metric has a baseline, and says what is under our control and what is not.
- [ ] Technical output is kept apart from user conclusions (monitoring ≠ swarm prediction; preparation ≠ departure).
- [ ] Failure modes are listed, each with a mechanism and a test, with margin from the target.
- [ ] Targets and thresholds are frozen before final testing, and tuning data is kept separate from test data.
- [ ] Negative findings appear in the progress table, risks, assumptions and plan.
- [ ] Every capability appears in the blocks, spec, tests, risks, budget and scope.
- [ ] "Not included" is explicit, with a technical reason for each excluded item.
- [ ] Instrument accuracy is real (not resolution), and every number has units.
- [ ] Privacy, approvals and outside partners are covered. PlayAble had Helsinki committee, Soroka and TOM. BeeSense has Zippory Honey and the beekeeper's consent.
- [ ] Table and figure numbering, cross-references and the table of contents are up to date after every change.
- [ ] Plain, direct language: short sentences, no superlatives, no "honestly" or "exactly".
- [ ] Every fix from `PDR-revision-response.md` is still true in the PRE.

## Writing style (from PlayAble's versions)
- Short sentences. "The problem it addresses is motivation: …" became "The problem is motivation. Rehabilitation is long…".
- Open a section by saying what its table shows: "Table I lists our objectives and how we will decide whether each one was met."
- Use first person plural ("we compared", "we ordered"), and past tense for work already done.
- Define each term at first use (p95, ROM, SUS, PoC).
- Use IEEE format: tables numbered in Roman numerals (TABLE I.), figures as "Fig. N.", numbered equations, references in order of appearance.

## Suggested priorities for the BeeSense PRE
Based on `pre-report-plan.md` (status as of 03.12.2026):
1. **Progress since the PDR** table: what has been measured so far (piezo, current, HX711, ESP-NOW) and what is planned up to the go/no-go gate.
2. A consistency pass over every number changed since the PDR: 8 kS/s ADC decimated to 2 kS/s, 128 B v2 packet, feasibility gate moved to 24.01.2027, BOM.
3. A failure-mode section (node, gateway, link, energy) with matching tests in Section 6.
4. A check that every item in `PDR-revision-response.md` is still reflected in the PRE.
