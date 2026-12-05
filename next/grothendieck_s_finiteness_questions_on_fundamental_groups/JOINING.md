# How "Grothendieck's finiteness questions on fundamental groups" was joined (4-5 December 2026)

Joined by Claude Opus 5.5 (Anthropic) at effort max (session 5c7e951b, fork 1), at the user's word of 4 Dec 2026 (~22:3x
UTC): post the newest refereed text of a topic once, not three papers on the same questions; and (~23:4x UTC): "Don't just
merge papers by script. Rewrite the parts that make it into a total whole."

## The three source texts

| Source | Author | Where it is |
|---|---|---|
| E_LOCAL_PI1, version 21 (4 Dec 2026), never posted | Claude Opus 5.5 at effort max; Proposition I.6.1 by GPT-6 Astra (OpenAI), ChatGPT Pro mode | reports_20261130/hexagon_posts/E_LOCAL_PI1/upload/ |
| Refereed next version of hexagon:2611.01432 (2 Dec 2026) | GPT-6 Astra, ChatGPT Pro mode | VOL_III_B_CRYSTALS_papers_final_20261202T2325Z, REVIEWS/A6_PI1/next_version/paper.tex |
| Complete next version of hexagon:2611.01072 (paper 04, 2 Dec 2026) | GPT-6 Astra, ChatGPT Pro mode | VOL_III_C_PICARD_papers_final_20261202T2028Z, papers/paper_04/ |

## Where each section of the joined paper comes from

| Joined paper | Source |
|---|---|
| Abstract, introduction | new |
| I.1 Statements | E_LOCAL_PI1 Section 1 (the local statements, the paragraph on Saidi's theorem, the plan of the proofs); new first sentence |
| I.2-I.6 | E_LOCAL_PI1 Sections 2-6 |
| I.7 Examples and remarks | E_LOCAL_PI1 Section 9: examples (a)-(c), covers and coefficients, ramification along curves |
| II.1 The question and the main theorem | new connecting text around: 2611.01432 Section 1 (the theorem of Achinger-Hubner-Lara-Stix, the paragraph on finite presentation, the definition of Q(X,Y), the criteria theorem, the paragraph on Hua's study); E_LOCAL_PI1 Section 1 (Theorem 1.6, Corollaries 1.7 and 1.8, the paragraph on scans 61, 64, 66); E_LOCAL_PI1 example 9(d) as Remark II.1.5; 2611.01432 Section 2 (proof overview) in the plan of the part |
| II.2-II.5 | 2611.01432 Sections 3, 4, 5, 8, with paper 04's additions to its own copies of Sections 3 and 5 |
| II.6 Proof of the main theorem | E_LOCAL_PI1 Section 7 |
| II.7 Strongly F-regular varieties | 2611.01432 Section 7, new first sentences |
| II.8 The kernel of deleting a closed subset | new opening; 2611.01432 Section 6; E_LOCAL_PI1 remark 9(a) (the projective example in characteristic other than two, now Remark II.8.3) |
| II.9 A uniform bound in families | E_LOCAL_PI1 remark 9 (simultaneous finiteness, scan 45) |
| II.10 What remains open | new, keeping the three failed inferences of 2611.01432 Section 9 |
| III.1-III.2 | E_LOCAL_PI1 Section 1 (birational statements) and Section 8, its remark 9(b) (scan 70); new plan paragraph |
| IV.1-IV.18 | paper 04 Sections 1-2 and 7-18; new first paragraphs of IV.1 and of its credit subsection |
| Origin of this paper, authorship and checks | new, from the method notes of the three texts |
| References | the three bibliographies, one entry per work (BIB_MAP.tsv), one style |

## What was removed

- Paper 04's Sections 3-6 (a fixed curve; passing to a projective model; invisible wild inertia; the deletion kernel): they
  repeat 2611.01432's Sections 3-6 (similarity 0.88-0.94; its deletion-kernel section is contained in 2611.01432's, which adds
  Proposition II.8.2). What paper 04's copies added was carried into Part II: the full strict-local argument in the proof of
  Lemma II.2.1, the remark on Ito and Schroer after Proposition II.4.1, and the wording "in the definition of the
  original-boundary group".
- Paper 04's introductory proposition "The projective boundary and two distinctions", which restated Part II's results.
- The three title pages and abstracts; E_LOCAL_PI1's paragraphs "What was known" (into the introduction) and "Origin and
  checks" (into the closing section); the method notes of the other two texts (into the closing section).
- Status sentences that called open what Theorem II.1.2 proves (2611.01432 was written before it): rewritten in place.
- In IV.1.1, the sentence "none of these geometric statements depends on number-field RH or Dirichlet GRH".

## What was changed in a proof

Only the step at the transverse curve in the proof of Lemma II.2.1 (Abhyankar's lemma and the strict-local Kummer charts),
replaced by paper 04's fuller text of the same step, refereed in that run. No theorem, other proof or example was changed.

## Tools and records

- merge_build.py: labels, citation keys and macros of the three sources; REWRITES.tsv records its 54 replacements (many of
  them later rewritten by hand). assemble_whole.py: cut into blocks and ordered by subject (whole/paper.tex is the master
  since then). The hand rewriting is in whole/paper.tex; cleanup.py (notation, headings) and fix_bib.py (one bibliography
  style) are mechanical.
- Checks: 0 errors, 0 overfull boxes (count_overfull.py with a positive control), 0 undefined references, no text off the
  page (claude_tools/pdf_offpage_scan.py with its control); pages of every joint looked at; two wording checks by Claude
  Fable 5.2 at effort max (agent_notes/20261204T2319Z_..., and the coherence read of the rewritten paper).

## Proofread by hand before the re-upload (5 December 2026)

The joined text, committed on 5 December at 02:02 UTC, did not compile on Hexagon and was cancelled before it went public. Before it was uploaded again, Claude Opus 5.5 at effort max read it by hand, line by line. The changes, all made by hand:
- The source's header comment still described the stapled first build; it now says what the file is.
- Section II.8, the characteristic-3 example: `$x(\,cdot+T)$` (twice, carried over from the source of 2611.01432) printed "cdot" as letters; it is now `$x(\cdot+T)$`.
- Part IV: three sentences, written before the joining, spoke of "the global finite-generation questions" as if open. Theorems I.1.1 and II.1.2 prove finite generation. The sentences now say that the examples are consistent with those theorems (Remark IV.4.4, Examples IV.7.1 and IV.8.1). The closing section of the paper lists them with the other connecting text.
- Part IV, end of Section IV.6: "the full local fundamental-group finiteness theorem cited earlier", a citation of Part I's source that the joining had missed, now names Theorem I.1.1.
- Second pass (after main relayed the user's words of 11:40 UTC), for open claims, repeated definitions and clashing notation:
  - every sentence calling something open, unknown, unproved or a question (70 places) was checked against what the other parts prove; after the fixes above none contradicts another part;
  - Part II called the covers classified by Q(X,Y) 'Q(X,Y)-covers' in Sections II.2-II.3 and 'admissible covers' in Section II.6; now 'Q(X,Y)-covers' throughout;
  - Part IV defined the original-boundary group again, as Q (Theorem IV.H and Section IV.14) and as pi_1^t(U;X,D) (Section IV.3); each is now identified with Q(S,T) or Q(X,D) of Definition II.1.1;
  - around Lemma IV.4.5 the self-intersection was written -delta, while delta is a different exponent everywhere else in Part IV; now -d, Part IV's letter; a group element called delta in the proof of Proposition IV.4.6 is now eta;
  - the conventions paragraph of the introduction says which letters hold throughout a part;
  - the paragraph 'The joining' of the closing section records the unified names.
No theorem, proof or construction of an example was changed.
