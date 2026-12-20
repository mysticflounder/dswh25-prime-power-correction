# Math Skeptic Audit: DSWH25 prime-power correction note (second pass of 2026-12-19)

**Target**: `docs/paper/dswh25-prime-power-correction-note-draft.md`
(SHA-256 `7b85ee991ad88f4780d8005d12c52528b5b1c499937b44b6f84d2cfbefb76839`,
651 lines, last modified 2026-12-19 18:38:38; the digest was the same at the
start and at the end of this audit), with the paired
`docs/paper/dswh25-prime-power-correction-note-draft.pdf`
(SHA-256 `e0253c2c3face4569cce50167477aa81884a0afb8ac33237eb677cdc5ce1f2d6`,
18 pages, created 18:38:39)
**Source**: `docs/references/dorville-etal-2025.pdf`
(SHA-256 `d76426b767d55d6f567d8a238137f90a70d4ca6f251a4fda084f142457813388`,
matches the digest in the note at `:584-587`; `pdftotext -layout`, 19 pages)
**Date**: 2026-12-19
**Verdict**: NEEDS WORK
**Claims audited**: 32 ledger rows (22 confirmed, 0 downgraded, 0 upgraded,
0 to restate, 5 to clarify [F1–F5], 3 strengthen candidates, 2 unchecked)

Line numbers below are lines of the Markdown target. Source page numbers are
the journal page numbers printed in the source PDF. This is a fresh pass. I
read the note in full before I opened the 2026-12-19 report
(`docs/skeptic-dswh25-prime-power-correction-note-2026-12-19.md`), and I took
each earlier finding's status from that report's text and re-derived it from
the current note and the source. I did not read the 2026-10-11 report.

## Summary

The four headline claims hold and carry the labels their evidence supports. I
found no mathematical error. Each proof step was re-derived by hand, every
quotation and page number of the source was compared with the PDF, and the
finite computations behind Claims 3 and 4 were re-run with my own code (see
"Computation record"). Of the seven blocking findings of the earlier report,
four are resolved by the current text (F1, F12, F15, F17), one is resolved in
its own section with a residue elsewhere (F8, see F5 below), and two are closed
only in part (F13, F18). The date field, the empty-colors wording and the
Case 3 restatement (earlier F21, F23, F14) are also in place.

The verdict is NEEDS WORK. Five items remain, all concerning scope wording,
a status word, a displayed inequality or table coverage. None changes
Claims 1–4. Two further items are unchecked in this pass (the Lean axiom
lists, F14, and the DOI and arXiv number of [1], F16); the second is exempt
from blocking under the task's rule and the first is not (see "Required before
CERTIFIED"):

- **F1** The new §8 sentence says a text search of the source "finds only the
  statements in the table below, together with the proofs of Theorems 9 and
  10". The source contains at least one more hit that has no row: p. 9, "The
  matching upper bound and the case where k ≥ p will be proven in Theorem 8."
  A second hit (p. 14, "we will need Corollaries 2, 5, 8, and Theorem 5") is a
  borderline case.
- **F2** "Values correct" in the S₄ row (`:552`) asserts the k = 1 value, which
  the note attributes to the source's Case 1 and does not re-derive. The word
  is not among the three phrases the §8 caveat limits.
- **F3** The Case 3 row, labelled PROVEN (pen-and-paper) in the matrix, writes
  the identity with a sum that is ill-formed at i = 1 and leaves the last
  inequality step unstated.
- **F4** The matrix has no row for §4.1, and its "Downstream dependency
  entries" row carries a bookkeeping label while the table makes mathematical
  assertions.
- **F5** §4.2 marks the diagnosis as "This note reads …". The Exact-target
  section (`:35`) and the Conclusion (`:626-629`) state the same diagnosis as a
  fact.

Largest overclaim risk: the exhaustiveness claim in the §8 scope sentence (F1),
because one source hit falsifies it, and "Values correct" (F2). Largest
underclaim: the note proves the counterexample family only for p = 2 (§6.2),
but Corollary 6.2 together with (2.1) gives a counterexample to the printed
middle branch for every prime p and every i ≥ 3 (S2 below). The earlier report
recorded one odd-prime instance, q = 27 with k = 5 = i(p−1) − 1, and said a
family there "needs a new argument". The family at k = i(p−1) is a different
one and needs only Corollary 6.2 and (2.1). My argument for it is short and
unaudited by anyone else.

### Status of the earlier blocking findings

| Earlier finding | Status in the current text | Where |
|---|---|---|
| F1 side conditions at (2,3,8,3) | RESOLVED. The new paragraph states i = 3 ≥ 2, 2 ≤ u = 3 ≤ 4, k = 3 outside the first branch (k ≤ 1) and the third (k ≥ 4), so one value 5. I computed the set of applicable printed values at ℓ = 8, 10, 12, 14 and it is {5} each time. | `:121-124` |
| F8 reading of the printed proof; hybrid matrix label | RESOLVED for §4.2 and the matrix. The printed sentences are quoted (verbatim apart from l typeset as ℓ), the reading is introduced by "This note reads", and the matrix row is split into a source-check row and a PROVEN row. A residue remains at §11 and `:35` (F5). | `:239-244`, `:606-607` |
| F12 Example 1 paraphrase | RESOLVED. The row now quotes "no two numbers from {2,4,6,8} can belong to the same 8-sum-free set modulo 8", which matches p. 13. | `:548` |
| F13 §8 coverage | PARTLY RESOLVED. Rows were added for the Introduction and Concluding Remarks, the S₄ remark, the S₈/S₉ remarks, and the row is now named "Problem 1". The new scope sentence is itself inaccurate (F1). | `:534-538`, `:551-554` |
| F15 "recoverable" | RESOLVED as worded ("can be derived from the unaffected Case 1 and Case 3 arguments", the wording that report proposed). The S₄ row's "Values correct" raises a similar question (F2). | `:547`, `:552` |
| F17 SAT artifact unnamed | RESOLVED. The note names `docs/phase2-S8-table.md` and the k = 3, ℓ = 8 entry. I confirmed the entry. | `:565-568` |
| F18 matrix | PARTLY RESOLVED. The hybrid label is split, the cap rows are reworded for general m, and rows were added for §4.3/§7.1, Example 1, Case 3 and §8. No row exists for §4.1 (F4). | `:594-622` |
| F14 Case 3 restatement | ADOPTED. The new inequality has a notation and justification gap (F3). | `:546` |
| F21 date; F23 wording | RESOLVED. | `:4`, `:54` |
| F11, F22 | Not adopted, by the author's decision. Reported again below as strengthen candidates S1–S3. | |
| F19 DOI and arXiv number of [1] | Still UNCHECKED (no fetch). | `:645-647` |

## Claim ledger

Labels: PROVEN-P = PROVEN (pen-and-paper); PROVEN-L = PROVEN (Lean);
EV = EMPIRICALLY VERIFIED; SRC = checked against source (bookkeeping, no
mathematical claim).

| ID | Location | Claim | Stated label | Supported label | Verdict |
|----|----------|-------|--------------|-----------------|---------|
| L1 | `:24-26`, `:104-124` | Claim 1: the printed middle branch gives S₈(3,8) = 5 | SRC + PROVEN-P (matrix rows 1–2) | SRC for the transcription; PROVEN-P for the arithmetic and the single-value side conditions | OK |
| L2 | `:27-29`, `:298-339` | Claim 2: Lemma 2(2) is false; {2,6} meets its hypotheses and is 8-sum-free mod 8 | PROVEN-P | PROVEN-P (+EV) | OK |
| L3 | `:30-31`, `:343-375` | Claim 3: S₈(3,8) = 7 | PROVEN-P | PROVEN-P (+EV: 3^N enumeration, N ≤ 9) | OK |
| L4 | `:32-33`, `:405-450` | Claim 4: Theorem 6.1 and Corollary 6.2 | PROVEN-P | PROVEN-P (+EV, q ≤ 64, spot checks to q = 343) | OK |
| L5 | `:62-78` | Lemma 1.1, "equation (2) of [1], with the same argument" | PROVEN-P (and PROVEN-L for the integer-partition form) | PROVEN-P; the equation number and argument match Chappelon et al. §1.1, p. 3 | OK |
| L6 | `:135-169` | Lemma 3.1 and its two consequences | PROVEN-P | PROVEN-P | OK |
| L7 | `:178-225` | §4.1: relabeling, j₁ < i, (4.1) and (4.2) imply each other | PROVEN-P | PROVEN-P | OK (no matrix row: F4) |
| L8 | `:237-250` | §4.2: the printed sentence, the reading, the form of the error | SRC (matrix row 4) and PROVEN-P (row 5) | SRC for the quotation; PROVEN-P that the dismissal cannot establish Lemma 2(2) | OK (F5 for other sections) |
| L9 | `:266-292`, `:495-515` | §4.3 and §7.1 surviving and failed subcases | PROVEN-P | PROVEN-P (+EV, 2303 pairs) | OK |
| L10 | `:52-58` | Definition with empty colors allowed; attribution to [1, Section 1.1] and [2] | none | SRC; the same objects as source p. 2 ("some of the Sᵢ could be empty sets") and as Chappelon et al. §1.1 | OK |
| L11 | `:4` | Date field "December 2026 — draft" | none | bookkeeping; consistent with the file's date | OK |
| L12 | `:121-124` | §2: middle branch applies at (2,3,8,3) and gives one value | PROVEN-P (matrix row 2) | PROVEN-P (+EV) | OK |
| L13 | `:476-491` | §6.2: the printed branch disagrees with the exact value for every i ≥ 3 at p = 2 | PROVEN-P | PROVEN-P | OK |
| L14 | `:534-538` | Scope sentence of §8 | SRC | the exhaustiveness claim is false by at least one hit | CLARIFY (F1) |
| L15 | `:542-545`, `:549-550` | Rows: Lemma 2(2), Case 2, piecewise theorem, Case 1, Theorems 6/7, Theorems 9/10 | SRC with caveat | SRC, verified | OK |
| L16 | `:546` | Case 3 row: conclusion also follows from Corollary 6.2 | PROVEN-P (matrix row 17) | PROVEN-P claimed; notation and justification gap | CLARIFY (F3) |
| L17 | `:547` | Corollary 8 row | SRC with caveat | SRC, verified | OK |
| L18 | `:548` | Example 1 row | SRC + PROVEN-P (row 16) | SRC + PROVEN-P | OK |
| L19 | `:551` | Introduction (p. 3) and Concluding Remarks (p. 18) row | SRC | SRC, pages verified; the p. 9 forward reference is missing (F1) | OK |
| L20 | `:552` | S₄ remark row, "Values correct" | none (SRC by implication) | k ≥ 2: PROVEN-P by Corollary 6.2; k = 1: attributed to the source's Case 1, not re-derived; "correct" outside the caveat's phrases | CLARIFY (F2) |
| L21 | `:553` | S₈/S₉ remark row | PROVEN-P (§6.2) by implication | PROVEN-P + EV (ℓ = 8, 10, 12, 14) | OK |
| L22 | `:554` | Problem 1 row | SRC | SRC; holds for the questions as posed | OK |
| L23 | `:556-561` | Caveat on three status phrases | n/a | accurate for the phrases it names; the other phrases are supported (F2) | OK |
| L24 | `:565-569` | SAT run recorded in `docs/phase2-S8-table.md` | SRC | SRC, entry found; export allow-list excludes the file | OK |
| L25 | `:571-580` | Lean declarations and axiom list | PROVEN-L | declarations located; no `sorry`, axiom, `native_decide`, `unsafe`, `implemented_by`, `extern` text in the three files read; axiom list not re-measured here | UNCHECKED (blocks CERTIFIED under the task's rule; F14) |
| L26 | `:594-622` | Completion matrix | convention at `:594-599` | rows verified; coverage and one label questioned | CLARIFY (F4) |
| L27 | `:35`, `:626-632` | Diagnosis "reversed use" stated as fact | none | the reading is flagged only at §4.2 | CLARIFY (F5) |
| L28 | `:645-651` | References [1], [2] | SRC | authors, initials, venue, volume, article number match the PDFs; DOI and arXiv number of [1] not checkable here | UNCHECKED (F19 of the earlier report) |
| L29 | PDF | PDF agrees with the Markdown; §8 and §10 tables complete | n/a | verified (13 and 20 rows) | OK |
| L30 | `:8-9` | "the smallest counterexample produced by the present analysis" | implicit | true as hedged; the unhedged statement is provable | STRENGTHEN CANDIDATE (S1) |
| L31 | `:476-491` | Counterexamples are given for p = 2 only | n/a | the same argument gives every prime p, every i ≥ 3 (my argument, unaudited; EV on the scope in (i)) | STRENGTHEN CANDIDATE (S2) |
| L32 | `:62-75`, `:405-450`, `:546` | Unused hypotheses; Case 3 threshold strictly non-minimal for i ≥ 3 | n/a | stronger statements are available | STRENGTHEN CANDIDATE (S3) |

## Findings

### F1: §8 scope sentence is not exhaustive
- **Pass**: negative
- **Location**: `:534-538`
- **Quote**: "A text search of the 2025 paper for “Lemma 2”, “Theorem 8” and “Corollary 8” finds only the statements in the table below, together with the proofs of Theorems 9 and 10. Lemma 1 and Corollary 6 precede Lemma 2, and the written proofs of Theorems 6 and 7 cite neither Lemma 2 nor Theorem 8."
- **Stated label**: SRC (matrix row 18, "Downstream dependency entries")
- **Evidence present**: I searched the source text page by page, with whitespace joined and line-end hyphen breaks checked (the text contains no "Theo-rem", "Lem-ma" or "Corol-lary" split). Hits, by page:
  - p. 3: "Our most general result (Theorem 8) gives the explicit values of S_{p^i}(k, l)". In the table (Introduction row).
  - **p. 9: "The matching upper bound and the case where k ≥ p will be proven in Theorem 8."** This sentence sits between Lemma 1 and Corollary 6. It is in no row and is not part of the proofs of Theorems 9 and 10.
  - p. 10 to 11: Lemma 2 statement; part 1 and part 2 used in the proof of Theorem 8, Cases 1 and 2. In the table.
  - p. 11 to 12: Theorem 8 statement and the sentence "We end this section with some consequences of Theorem 8", the S₄ remark, Corollary 8, "by Theorem 8, we may obtain some of the values of S₈(k, l) and S₉(k, l)", Example 1 ("By Theorem 8", "the proof of Theorem 8", part 1 and part 2 of Lemma 2, p. 13). In the table.
  - p. 13 and p. 15: "By Corollary 8" in the proofs of Theorems 9 and 10. In the table.
  - **p. 14**, introduction to Section 7: "In particular, we will need Corollaries 2, 5, 8, and Theorem 5." It lies before the statement of Theorem 10 and is an outline, so whether it is "the proof of Theorem 10" is a judgement. A literal search for "Corollary 8" does not find it, since the text reads "Corollaries 2, 5, 8".
  - p. 18: "Our most comprehensive result is Theorem 8" and "Theorem 8 gives some of the values of S₈(k, l) and S₉(k, l)". In the table.
  - No hit lies in the proofs of Theorems 6 and 7 (pp. 6–9). Lemma 1 and Corollaries 6 and 7 precede Lemma 2. I found no proof that depends on Theorem 8 or Lemma 2 under another name, but the source refers to these results without naming them in four places, which a name search cannot find: the abstract (p. 1) and p. 3, "Using these results, we determine … m = 4, 5, 6, 7"; p. 10, "it would be ideal to find exact values for S_{p^i}(k, l) for 1 ≤ k ≤ p^i − 2. We will be able to do so when l is large enough"; p. 13, "we apply the above general results to determine the values of S₅(k, l) and S₇(k, l)"; p. 14, "using some of the general results we have proven thus far". The only statements those later sections cite by name are Corollaries 2, 5, 6, 8, Theorem 5 and Lemma 1.
  - Lemma 2(1) is found by a "Lemma 2" search and has no row of its own. The Case 1 row says the proof uses "Lemma 2(1), not Lemma 2(2)", which implies but does not state that part 1 is unaffected. Part 1 is sound (a unit b − a gives t with 0 ≤ t ≤ p^i − 1 ≤ ℓ).
- **Actual label**: SRC with a false exhaustiveness claim: at least the p. 9 hit is not covered.
- **Verdict**: CLARIFY
- **Reason**: The sentence says "finds only". One unlisted hit makes it false as written. The unlisted hit is not a proof dependency (Corollary 6 does not use Theorem 8). It does describe Theorem 8 as proving "the case where k ≥ p", the same overstatement the Introduction and Concluding Remarks row records, so it belongs with that row. The sentence also names Lemma 1 and Corollary 6 as the prime-power statements preceding Lemma 2 but omits Corollary 7, which is of the same kind and also precedes Lemma 2 (its proof cites Theorems 1, 2 and Corollary 5, so nothing depends on Theorem 8).
- **Path forward**: Add the p. 9 sentence to the Introduction and Concluding Remarks row ("Introduction (p. 3), the sentence before Corollary 6 (p. 9) and Concluding Remarks (p. 18)"), mention the p. 14 outline, list Corollary 7 with Lemma 1 and Corollary 6, and add a row "Lemma 2(1): not affected"; or reword the sentence to "finds the statements in the table below, a forward reference before Corollary 6, the outline of Section 7 and the proofs of Theorems 9 and 10".

### F2: "Values correct" in the S₄ row asserts the k = 1 value
- **Pass**: negative
- **Location**: `:552`, `:556-561`
- **Quote**: "“Not affected”, “remains valid” and “can be repaired” in this table have a limited meaning: the identified error in Lemma 2(2) is not a dependency of the stated item, or the dependency can be replaced by an argument that does not use it. None of these entries is a new independent verification of every line of that item." The S₄ row (`:552`) reads "Values correct; not affected by this error".
- **Stated label**: SRC with the caveat (matrix row 18)
- **Evidence present**: The S₄ row reads "At $p=2$, $i=2$ they come from Case 1 ($k=1$) and Case 3 ($k\ge2$). The value $3$ for $k\ge2$ also follows from Corollary 6.2, because $i(p-1)=2$." For k ≥ 2 the value 3 is proved by Corollary 6.2 (PROVEN-P in the note). For k = 1 the value 1 is attributed to the source's Case 1, which this note does not re-derive, and "Values correct" is not one of the three phrases the caveat limits ("Not affected", "remains valid", "can be repaired"). Nothing in the note proves S₄(1,ℓ) = 1. On my side: Case 1 uses Lemma 2(1), whose proof is sound (a unit b − a gives t with 0 ≤ t ≤ p^i − 1 ≤ ℓ), and exact S₄(1,ℓ) = 1 for ℓ = 2, 4, …, 12 by exhaustive search; neither fact is in the note. The source's Theorem 6 also states the k = 1 value and does not cite Lemma 2 or Theorem 8.
  - The other status phrases outside the caveat list are not findings. "Value remains correct" (Example 1 row, `:548`) follows from Theorem 5.1 and Lemma 1.1 (a valid 3-coloring of [1,7] is a valid 4-coloring with an empty class). "Can be derived from the unaffected Case 1 and Case 3 arguments" (Corollary 8 row, `:547`) is attributed to the source's arguments and is the wording the earlier report proposed. "Unaffected" (Problem 1 row, `:554`) concerns questions, not a dependency (F12).
- **Actual label**: PROVEN-P for the k ≥ 2 half of the row; for the k = 1 half, SRC at most (an attribution to the source's Case 1, worded as a verified value).
- **Verdict**: CLARIFY (minor)
- **Reason**: The word "correct" asserts that the k = 1 value was checked. The note attributes it to Case 1 and does not check it, and the caveat that limits the meaning of status words does not name this one.
- **Path forward**: Reword the S₄ row to "k ≥ 2: also proved by Corollary 6.2; k = 1: rests on the source's Case 1 (not re-derived here)", or add "values correct" to the caveat's list.

### F3: Case 3 row: identity at i = 1 and the last inequality step
- **Pass**: negative
- **Location**: `:546`, matrix row at `:619`
- **Quote**: "The conclusion also follows from Corollary 6.2, because $p+p^{i-1}-2=(p-1)+(p-1)(1+p+\cdots+p^{i-2})\ge i(p-1)$."
- **Stated label**: PROVEN (pen-and-paper), "Case 3 numerical conclusion from Corollary 6.2", status done (`:619`). The convention at `:594-595` defines PROVEN (pen-and-paper) as "a complete argument in this note with no gap".
- **Evidence present**: The identity p^{i−1} − 1 = (p−1)(1 + p + ⋯ + p^{i−2}) holds for i ≥ 2. Case 3 is stated for i ≥ 1 (`:97`, source p. 12), and at i = 1 the displayed sum has exponents up to p^{−1}; the identity then needs the sum to be empty and equal to 0. The inequality "≥ i(p−1)" needs (1 + p + ⋯ + p^{i−2}) ≥ i − 1, which holds because the sum has i − 1 terms, each at least 1. That count is not written. Computation (h) confirms the identity (with the empty sum at i = 1) and the inequality for every prime p < 60 and 1 ≤ i ≤ 14, with equality exactly for i ∈ {1, 2}.
- **Actual label**: PROVEN (pen-and-paper) is supported by the mathematics. As written, the step is not gap-free in the note's own sense.
- **Verdict**: CLARIFY (minor)
- **Reason**: The mathematics is right; the label's definition is "no gap", and the display is ill-formed at one admitted value of i and omits the counting step.
- **Path forward**: Add "(the sum has i − 1 terms, each at least 1, and is empty for i = 1)" or treat i = 1 separately (equality).

### F4: completion matrix coverage and one label
- **Pass**: negative
- **Location**: `:594-622`
- **Quote**: "| Downstream dependency entries | Checked against source | done | Section 8 | No |"
- **Stated label**: convention at `:594-599`: "“Checked against source” records that a statement was compared with the archived journal PDF; it is bookkeeping and makes no mathematical claim."
- **Evidence present**: I checked each of the 20 rows against the text: rows 2, 3, 5–9, 11–17 carry PROVEN (pen-and-paper) and their evidence cells point to existing, complete arguments (row 17's argument has the gap in F3); row 10 is PROVEN (Lean) and "No (Lemma 1.1 stands without it)"; rows 1, 4, 18 are the only "done" rows below PROVEN and are all "Checked against source"; rows 19 and 20 are open and say so. Findings:
  - (a) No row covers §4.1 (the relabeling to j₁ ≤ j₂, j₁ < i, and the two-way implication of (4.1) and (4.2)). Those steps feed rows 5 and 15 and are advertised by the abstract ("We reconstruct the proof"). They are not load-bearing for Claims 1–4, because §4.4–4.5 compute the counterexample directly, but they are mathematical statements with a proof in the note.
  - (b) Row 18 gives §8 a bookkeeping label. §8 also asserts mathematical facts that rows 5–7, 14 and 17 prove ("False as printed" for Lemma 2(2), "Affected at S₈(3,ℓ)", the Case 3 conclusion) and a fact that nothing in the matrix covers (F2: S₄ at k = 1).
  - (c) Row 14 ("Show infinitely many disagreements") says "No for the smallest counterexample" under "Load-bearing?". The abstract advertises the infinite family (`:16`), so the cell is a restriction to Claim 3, not a statement that the family is optional. This is accurate as worded.
- **Actual label**: all PROVEN rows are supported at their labels (row 17 modulo F3). Row 18's label is narrower than the content of what it covers.
- **Verdict**: CLARIFY (minor)
- **Reason**: The earlier report asked for rows for §4.1/§4.3/§7.1, the §8 entries and Example 1. All but §4.1 were added. Row 18 now mixes a bookkeeping label with a table that contains proved statements.
- **Path forward**: Add a PROVEN (pen-and-paper), non-load-bearing row "Setup of the printed mixing argument (§4.1)", or extend row 15's evidence cell to "Sections 4.1, 4.3 and 7.1". Reword row 18 to "Status phrases in §8 compared with the source; proved items are rows 5–7, 13–17".

### F5: the diagnosis is a reading in §4.2 and a fact elsewhere
- **Pass**: negative
- **Location**: `:35`, `:626-629`; compare `:242-244`
- **Quote**: "Claims 1 and 2 identify the source and logical form of the error." and "The error in the 2025 prime-power formula comes from a reversed use of the linear congruence solvability criterion. … The published proof treats that outcome as excluding the coefficient case". §4.2: "This note reads the divisibility $p\mid k_1(\ell-1)$ as derived from the existence of a solution of the source congruence, so that the printed argument shows that no solution exists in this case."
- **Stated label**: none at `:35` and `:626`; SRC for the printed sentence and a flagged reading at §4.2
- **Evidence present**: The printed text (source p. 10) says "then we must have k₁(l − 1) ≡ 0 (mod p)" and does not mention a solution of the congruence. That p | k₁(ℓ − 1) follows only if a solution exists, which is the natural reading and the one the note adopts. What the note proves does not depend on the reading: the case p | A occurs (§4.4) and the dismissal "this case cannot occur" is therefore false.
- **Actual label**: PROVEN (pen-and-paper) for "the dismissal is false"; SRC plus a stated reading for "the printed argument has the form …".
- **Verdict**: CLARIFY (minor)
- **Reason**: The reading is marked as a reading at §4.2 and stated without that mark in two other places. Claim 2 itself is unaffected.
- **Path forward**: At `:626` use "On the reading in §4.2, the error comes from …", and at `:35` say "the dismissal in the proof of Lemma 2(2) and its logical form".

### F6: Claim 1, the §2 paragraph and the transcription of (2.1)  [resolves earlier F1]
- **Pass**: negative
- **Location**: `:82-124`
- **Quote**: "Here $i=3\ge2$ and $2\le u=3\le p^{i-1}=4$, so the middle branch applies. The value $k=3$ lies above the range $k\le p-1=1$ of the first branch and below the range $k\ge p+(p^{i-1}-2)=4$ of the third branch, so (2.1) assigns this tuple the single value $5$."
- **Stated label**: SRC (row 1) and PROVEN-P (row 2)
- **Evidence present**: Source p. 11, Theorem 8: "Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and the three branches "k, if 1 ≤ k ≤ p − 1 and i ≥ 1", "up − 1, if k = p + (u − 2), i ≥ 2 and 2 ≤ u ≤ p^{i−1}", "p^i − 1, if k ≥ p + (p^{i−1} − 2) and i ≥ 1". (2.1) matches. The arithmetic is right (p + p^{i−1} − 2 = 4). The page range "pp. 11–12" is right (statement p. 11, Case 3 on p. 12). My code evaluates every applicable branch and asserts the set of values has one element: at (p,i,k) = (2,3,3) and ℓ = 8, 10, 12, 14 it is {5}.
- **Actual label**: SRC and PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: Complete and accurate.
- **Path forward**: none.

### F7: Claims 2 and 3, §4.4–4.5 and Theorem 5.1
- **Pass**: negative
- **Location**: `:298-375`
- **Quote**: "Thus $\lbrace 2,6\rbrace $ is $8$-sum-free modulo $8$. This single set disproves the published Lemma 2(2)." and "$$\boxed{S_8(3,8)=7.}$$"
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: Hypotheses of Lemma 2(2) at (p,i,ℓ,a,b) = (2,3,8,2,6) hold (source p. 10). The eight-fold sums from {2,6} are 16 + 4r, giving residues {0,4}, disjoint from {2,6}. Independent computations: iterated sumset, binary-exponentiation sumset and the literal multiset definition agree on all 5962 (subset, ℓ) tests with 0 disagreements; the full 3^N enumeration with the multiset test gives valid ≤3-colorings for N = 1, …, 7 (6 each for N = 4, …, 7, counting color names) and none for N = 8 and 9; the unique canonical partition of [1,7] is {1,3,5,7}, {2,6}, {4}. So S₈(3,8) = 7 without using the cap.
- **Actual label**: PROVEN (pen-and-paper), also EMPIRICALLY VERIFIED on the scope above
- **Verdict**: OK
- **Reason**: Complete; repetition is handled by the parity argument, the count r and the unique repeated sum.
- **Path forward**: none.

### F8: Claim 4, Theorem 6.1 and Corollary 6.2
- **Pass**: negative
- **Location**: `:405-450`
- **Quote**: "If $p\nmid(\ell-1)$, every class $C_{j,r}$ in (6.1) is $\ell$-sum-free modulo $p^i$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: The proof reduces each summand and the target mod p^{j+1}, obtains (ℓ − 1)p^j r, which is nonzero mod p^{j+1} because p ∤ (ℓ − 1)r, and uses j + 1 ≤ i. Each class is non-empty and the i(p − 1) classes cover [1, p^i − 1]. Computation (f): for all 27 prime powers q ≤ 64 and every ℓ with 2 ≤ ℓ ≤ 3q and p ∤ (ℓ − 1), 1893 instances, every class is ℓ-sum-free, with 0 disagreements between two independent sumset implementations; a literal multiset check on 176 small cases agrees; the congruence (6.2) held in 8100 random tuples. Negative control: the 285 instances with p | (ℓ − 1) all have failing classes. In every one of them each singleton class {r·p^{i−1}} fails, and in fact all classes fail. Spot checks at q = 81, 125, 128, 243, 343 for ℓ from q − 1 to q + 3 also pass.
- **Actual label**: PROVEN (pen-and-paper), also EMPIRICALLY VERIFIED on the scope above
- **Verdict**: OK
- **Reason**: Complete.
- **Path forward**: none.

### F9: §4.1 and §4.2 reconstruction and quotation  [resolves earlier F8]
- **Pass**: negative
- **Location**: `:178-250`
- **Quote**: "Indeed, an integer in $[1,p^i]$ with valuation $i$ must be $p^i$, leaving no distinct larger-valuation element in that interval." and "Its sentence is: “If $\gcd(k_2p^{j_2-j_1}-k_1,p)=p$, then we must have $k_1(\ell-1)\equiv0\pmod p$. This implies that $\ell\equiv1\pmod p$ for $\gcd(k_1,p)=1$. So, this case cannot occur.”"
- **Stated label**: PROVEN-P (relabeling) and SRC (quotation)
- **Evidence present**: The source, p. 10: "If gcd(k₂p^{j₂−j₁} − k₁, p) = p, then we must have k₁(l − 1) ≡ 0 (mod p). This implies that l ≡ 1 (mod p) for gcd(k₁, p) = 1. So, this case cannot occur." The words and symbols agree. Differences are typographic: the source writes l where the note writes ℓ, and the note's "Its sentence is" introduces three printed sentences. I judge this a verbatim quotation. The relabeling argument is right: if j₁ = i then every element of [1, p^i] of valuation at least i is p^i, so a distinct b with j₂ ≥ j₁ cannot exist. The phrase "larger-valuation" literally covers only j₂ > j₁; the case j₂ = j₁ = i is covered by the first half of the sentence (both would equal p^i). The source's own text only says "We may assume that i ≥ j₂ ≥ j₁" without a reason, so the note's justification is an addition.
- **Actual label**: PROVEN-P for the relabeling and for the two implications between (4.1) and (4.2) for integer t; SRC for the quotation
- **Verdict**: OK
- **Reason**: Quotation and arguments agree with the source. The one wording point is a harmless imprecision.
- **Path forward**: none.

### F10: Example 1 row  [resolves earlier F12]
- **Pass**: negative
- **Location**: `:548`
- **Quote**: "The printed claim that no two numbers from $\lbrace 2,4,6,8\rbrace $ can belong to the same $8$-sum-free set modulo $8$ uses the false Lemma 2(2); it fails at the pair $\lbrace 2,6\rbrace $. The printed inference that every number of $[1,8]$ must then be a singleton does not follow even if Lemma 2(2) is granted: part 1 of Lemma 2 says only that two elements of one class are congruent modulo $p$, so it does not separate $1,3,5,7$, which lie in the safe class $\lbrace 1,3,5,7\rbrace $."
- **Stated label**: SRC + PROVEN-P (matrix row 16)
- **Evidence present**: Source p. 13: "Notice that part 2 of Lemma 2 implies that no two numbers from {2, 4, 6, 8} can belong to the same 8-sum-free set modulo 8. Combining this with part 1 of Lemma 2, we infer that the only way to partition [1, 8] into sets that are 8-sum-free modulo 8 is to put each number in a singleton." The first printed step is correctly quoted. The second critique is correct as a statement about the derivation: from part 1 and part 2 alone, odd numbers can share a class, and granting part 2 the derivation yields at least five classes, not eight. The printed conclusion is true for [1,8] only vacuously (no partition of [1,8] into safe sets exists, by Lemma 1.1), so "does not follow" concerns the derivation, as the note says.
- **Actual label**: SRC + PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: Correct and now accurately quoted. Remark: the note's wording "does not follow" is about the inference, and the cell "which lie in the safe class" shows that no true statement about safe sets can force 1 and 3 apart; it does not show that the printed conclusion is false for [1,8].
- **Path forward**: none.

### F11: S₄ and S₈/S₉ rows: branches, values and pages
- **Pass**: negative
- **Location**: `:552-553`
- **Quote**: "For every even $\ell\ge8$ the printed middle branch gives $S_8(3,\ell)=5$, while Section 6.2 with $i=3$ gives $7$. The other values of $S_8$ and all values of $S_9$ are not re-derived here."
- **Stated label**: PROVEN-P (§6.2) by implication
- **Evidence present**:
  - Pages: p. 12 has "Furthermore, by Theorem 8, we may obtain some of the values of S₈(k, l) and S₉(k, l)" and the S₄ remark; p. 18 has "Theorem 8 gives some of the values of S₈(k, l) and S₉(k, l) whenever l is at least 7 or 8, respectively"; p. 3 has the Introduction sentence. All three page citations are right.
  - S₄ row: at p = 2, i = 2 Case 1 covers k ≤ p − 1 = 1; Case 3 covers k ≥ p + p^{i−1} − 2 = 2; at k = 2 the middle branch (u = 2) also applies and gives 3, the same value. Corollary 6.2 gives 3 for k ≥ i(p − 1) = 2 and even ℓ. Computation (d): exact S₄(k,ℓ) = 1, 3, 3, 3, 3, 3 for k = 1, …, 6 and ℓ = 2, 4, 6, 8, 10, 12, which agrees with every applicable printed branch for ℓ ≥ 4.
  - S₈ row: the printed value at (p,i,k) = (2,3,3) is 5 for every ℓ with ℓ ≥ 7 and ℓ even, i.e. every even ℓ ≥ 8. Exact S₈(k,ℓ) for ℓ = 8, 10, 12, 14 and k = 1, …, 8: 1, 3, 7, 7, 7, 7, 7, 7 in each case. The printed values are 1, 3, 5, 7, 7, 7, 7, 7. The only mismatch is k = 3 (exact 7, printed 5), for all four ℓ. §6.2 with i = 3 gives 7 for every even ℓ ≥ 8.
  - S₉ (informational, not claimed by the note): exact S₉(k,ℓ) for k = 1, …, 5 and ℓ = 8, 11, 12, 14 is 1, 2, 5, 8, 8, equal to the printed values.
- **Actual label**: PROVEN-P for the S₈(3,ℓ) mismatch, EMPIRICALLY VERIFIED on ℓ = 8, 10, 12, 14; the S₄ k = 1 half is covered by F2
- **Verdict**: OK
- **Reason**: The values, branches and pages are right. The row does not claim that S₈(3,ℓ) is the only affected value and says so.
- **Path forward**: none.

### F12: Problem 1 row
- **Pass**: negative
- **Location**: `:554`
- **Quote**: "| Problem 1 | Unaffected | Correcting a claimed formula does not alter the questions as posed. |"
- **Stated label**: SRC
- **Evidence present**: Source p. 18: Problem 1 has five parts. Part 4 asks for S_{p^i}(k,l) when l < p^i − 1, which is disjoint from the range of Theorem 8. Parts 2 and 5 ask for S_m(k,l) with k < m − 1 and for m ≥ 8 without any restriction on l, so the corrected range (k < i(p − 1), l ≥ p^i − 1) is already inside the questions as posed. The source's lead-in "These results leave the following unresolved cases" does treat the Theorem 8 range as settled, so the list of open cases is longer than that sentence says; the questions are unchanged. The Introduction and Concluding Remarks row already covers the preceding sentence ("Our most comprehensive result is Theorem 8").
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The row says "questions as posed", and that holds.
- **Path forward**: none.

### F13: §9 SAT sentence  [resolves earlier F17]
- **Pass**: negative
- **Location**: `:565-569`
- **Quote**: "A SAT solver run recorded in the project file `docs/phase2-S8-table.md` (the entry for $k=3$ at $\ell=8$; not part of the public export) also produced the coloring (5.1), but no SAT output is needed for the theorem."
- **Stated label**: SRC (bookkeeping)
- **Evidence present**: `docs/phase2-S8-table.md`, section "ell = 8": "`k=3`: `S_8(3,8)=7`; SAT witness at `n=7` is `[1, 2, 1, 3, 1, 2, 1]`; `n=8` exceeds the universal upper bound `m-1=7`." The witness assigns color 1 to {1,3,5,7}, color 2 to {2,6} and color 3 to {4}, which is (5.1). The entry records no unsatisfiability certificate for n = 8, as the note says. `scripts/publish-public.sh` copies an allow-list of files into the export, and the phase 2 table is not in it. My exhaustive computation (§ Computation record) reproduces all 56 cells of that file's grid (k = 1, …, 8; ℓ = 2, …, 8).
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The artifact is named and the sentence matches it.
- **Path forward**: none.

### F14: §9 Lean claim
- **Pass**: negative
- **Location**: `:571-580`
- **Quote**: "`ModularSchur.no_valid_partition_of_ge_m` in the file `IntegerBridge.lean` (directory `lean/ModularSchur`) of the repository `mysticflounder/modular-schur`, with the consequence `ModularSchur.schurMod_is_greatest`. Both depend only on the axioms `propext`, `Classical.choice` and `Quot.sound`."
- **Stated label**: PROVEN (Lean) for the cap; the rest is stated to be prose mathematics
- **Evidence present**: `lean/ModularSchur/IntegerBridge.lean` defines `theorem no_valid_partition_of_ge_m (hm : 2 ≤ m) {ℓ k N : ℕ} (hN : m ≤ N) (P : Fin k → Finset ℕ) (hP : IsValidPartitionNat m ℓ k N P) : False` at line 171 and `theorem schurMod_is_greatest` at line 183. The file, `Basic.lean` and `Partition.lean` (the two imports) contain no `sorry`, `native_decide`, `axiom` declaration, `unsafe`, `implemented_by` or `extern`. The sources date from 2026-10-05 and the olean from 2026-12-17. `scripts/public-lean-modules.txt` lists `IntegerBridge`. I did not run `lake` or `lean`, so I did not re-measure the axiom list, and I did not compare the public repository's copy of the file.
- **Actual label**: PROVEN (Lean) is plausible and rests on the earlier audit's measurement; not re-measured in this pass
- **Verdict**: UNCHECKED. It blocks CERTIFIED under the task's rule, which exempts only RESTATE and STRENGTHEN CANDIDATE findings and the unchecked reference identifiers. No edit to the note clears it.
- **Reason**: The task forbade builds. The static checks do not contradict the claim. Matrix row 10 is a "done" PROVEN (Lean) row that this pass did not verify.
- **Path forward**: `#print axioms` for both declarations in a session allowed to run Lean.

### F15: PDF agrees with the Markdown; tables complete
- **Pass**: negative
- **Location**: PDF, 18 pages (earlier report: 15)
- **Quote**: n/a
- **Stated label**: n/a
- **Evidence present**: `pdftotext` (raw and layout) of the current PDF and page renders of pages 11–17. Checked by text: the date line "December 2026 — draft", the abstract, the sentence "Because empty colors are allowed, …", the §2 paragraph (p. 3), the §4.2 quotation (pp. 5–6), the §8 scope sentence, the Case 3 row with the displayed inequality, the S₈/S₉ and Problem 1 rows, the §9 SAT sentence and Lean paragraph, the matrix convention, and the DSWH25 digest. A word-sequence comparison of the Markdown prose (math removed) with the de-hyphenated PDF text leaves only apostrophe forms, split compounds and table-layout order. By render, the §8 table has 13 rows (4 on p. 11, 2 on p. 12, 4 on p. 13, 3 on p. 14) with no clipped cell, and the §10 matrix has 20 rows (5 on p. 15, 8 on p. 16, 7 on p. 17). Both tables repeat their header on each page.
- **Actual label**: n/a
- **Verdict**: OK
- **Reason**: No drift between the two files.
- **Path forward**: none.

### F16: references [1] and [2]  (earlier F19)
- **Pass**: negative
- **Location**: `:645-651`
- **Quote**: "J. Chappelon, M. P. Revuelta Marchena, and M. I. Sanz Domínguez, “Modular Schur numbers,” *Electronic Journal of Combinatorics* **20**(2) (2013), Paper P61, doi:10.37236/2374, arXiv:1306.5635."
- **Stated label**: SRC
- **Evidence present**: `docs/references/chappelon-etal-2013.pdf` (SHA-256 `178b7791…3c02`): footer "the electronic journal of combinatorics 20(2) (2013), #P61", title and author names match; §1.1 (p. 2–3) gives the definition and equation (2), "Sm(k, l) ⩽ m − 1". The DSWH25 PDF matches reference [2] (title, authors, "#A62 INTEGERS 25 (2025)"). The DOI and arXiv number are not printed in the archived Chappelon PDF. `docs/references/references.json` has no entry for either paper. The project record `docs/references/chappelon-etal-2013.md` states a 2026-08-24 check against the publisher page and the arXiv record. I did not re-fetch.
- **Actual label**: SRC for authors, venue, volume and article number; the DOI and arXiv number are UNCHECKED in this pass
- **Verdict**: UNCHECKED (non-blocking)
- **Reason**: Not checkable without a fetch.
- **Path forward**: A registry entry carrying both identifiers, or an archived arXiv v1 PDF with a Crossref or publisher record, fetched in a session that may fetch.

### S1: abstract "smallest counterexample produced by the present analysis"
- **Pass**: positive
- **Location**: `:8-9`
- **Quote**: "At the smallest counterexample produced by the present analysis, the printed formula gives $S_8(3,8)=5$, while the exact value is $S_8(3,8)=7$."
- **Stated label**: implicit
- **Evidence present**: As hedged, the sentence is true. The unhedged statement ("(p,i,ℓ,k) = (2,3,8,3) is the smallest counterexample, by modulus, then ℓ, then k") holds: the middle branch needs i ≥ 2, so the only modulus below 8 with a middle branch is 4, where k = 2 = i(p−1) falls under Corollary 6.2 and the printed value 3 equals the exact value for every even ℓ ≥ 4 (computation (d), ℓ = 4, …, 12). At modulus 8 the least admissible ℓ is 8 and the only mismatch among k = 1, …, 8 is k = 3 (computation (c)).
- **Actual label**: the hedged sentence carries no proof label. The unhedged statement rests on the argument above, which is mine and has not been audited by anyone else, so under the project rule it is not labelled PROVEN here; it is EMPIRICALLY VERIFIED on the scope of computations (c) and (d)
- **Verdict**: STRENGTHEN CANDIDATE (non-blocking)
- **Reason**: The note asserts nothing false here; the hedge keeps the sentence accurate.
- **Path forward**: Either keep the hedge or add the short minimality argument and have it audited. See "Weasel words".

### S2: a counterexample for every prime p and every i ≥ 3
- **Pass**: positive
- **Location**: `:476-491`
- **Quote**: "Let $i\ge3$, take $p=2$, choose any even $\ell\ge2^i-1$, and put $k=i$."
- **Stated label**: PROVEN (pen-and-paper), for p = 2
- **Evidence present**: Take any prime p, any i ≥ 3, any ℓ ≥ p^i − 1 with p ∤ (ℓ − 1), and k = i(p − 1). Corollary 6.2 gives S_{p^i}(k,ℓ) = p^i − 1. In (2.1), k = p + (u − 2) with u = (i − 1)(p − 1) + 1. Here u ≥ 2, and u ≤ p^{i−1} − 1 because p^{i−1} − 1 = (p − 1)(1 + ⋯ + p^{i−2}) ≥ i(p − 1) ≥ (i − 1)(p − 1) + 1 for i ≥ 3 (the sum has i − 1 ≥ 2 terms and is at least (i − 2) + p ≥ i). So the middle branch applies, k < p + p^{i−1} − 2 (the third branch does not), k > p − 1 (the first does not), and the printed value up − 1 is at most (p^{i−1} − 1)p − 1 < p^i − 1. Computation (i) confirms for p ≤ 13 and p^i ≤ 5000 that the printed value differs from p^i − 1 at k = i(p − 1) exactly when i ≥ 3. The first odd-prime instance is (p,i,k,ℓ) = (3,3,6,26): printed 14, exact 26. The earlier report's single odd-prime instance had k = i(p − 1) − 1 (q = 27, k = 5, exact 17 against printed 11) and it said a family there needs a new argument; that is a different range from k = i(p − 1). The argument above uses the inequality from the Case 3 row, applied at k = i(p − 1).
- **Actual label**: an unaudited pen-and-paper argument of mine, which the project rule does not let me label PROVEN; EMPIRICALLY VERIFIED on the scope of computation (i). Its two ingredients, Corollary 6.2 and (2.1), are the note's own and are audited above (F6, F8)
- **Verdict**: STRENGTHEN CANDIDATE (non-blocking)
- **Reason**: The note's §6.2 is correct but narrower than its own Corollary 6.2.
- **Path forward**: State the general-p version beside §6.2 (u = (i − 1)(p − 1) + 1) and add a matrix row, after the argument is audited.

### S3: unused hypotheses; strict non-minimality of the Case 3 threshold
- **Pass**: positive
- **Location**: `:62-75`, `:405-450`, `:546`
- **Quote**: "This does not assert that its stated color threshold is minimal."
- **Stated label**: none
- **Evidence present**: (a) The proof of Lemma 1.1 uses ℓ ≥ 1 and any m ≥ 1; the stated m ≥ 2 and ℓ ≥ 2 are not used (the Lean statement already assumes only 2 ≤ m). (b) Theorem 6.1's ℓ ≥ 2 is unused, since p ∤ (ℓ − 1) already excludes ℓ = 1. (c) The inequality p + p^{i−1} − 2 ≥ i(p − 1) is an equality exactly for i ∈ {1, 2} and strict for i ≥ 3 (computation (h), p < 60, i ≤ 14; the difference is (p − 1)(1 + ⋯ + p^{i−2} − (i − 1)) ≥ p − 1 for i ≥ 3). So the source's Case 3 threshold is not minimal for i ≥ 3, which the hedge in the row does not say.
- **Actual label**: n/a
- **Verdict**: STRENGTHEN CANDIDATE (non-blocking)
- **Reason**: Optional strengthenings; the labels are accurate without them.
- **Path forward**: State (c) in the Case 3 row once F3 is fixed; state Lemma 1.1 for ℓ ≥ 1 if the Lean statement is to be matched.

## Weasel words

Searched the full text of the target for the four banned terms of the project rule (the noun and the adjective for interderivability, the phrase for identity of statements, and the prose abbreviation for a two-way implication) and for the proof-context list: clearly, obviously, trivially, "it follows", "one can show", similarly, WLOG, "without loss", presumably, likely, "we believe", "it seems", appears, should, immediate, certainly, easily, simply, natural, essentially.

- Banned prose words: none found. "precisely when" (`:140`) is a theorem statement with both directions proved; "implies the other" (`:221-222`) names both directions.
- `:247` "The coefficient itself can certainly be divisible by $p$." Supported by the instance A = 2 at (a,b) = (2,6) in §4.4. Acceptable; a forward reference would help.
- `:321-322` "The next subsection rules that out completely." Supported by §4.5, which treats every repetition pattern.
- `:377` "The proof is exhaustive despite its short length." Supported (parity, the count r, the unique repeated sum); I re-checked by enumeration.
- `:384` "natural coloring family": descriptive, not a proof step.
- `:533`, `:547` "should" is advice about repairing the source, not a proof step.
- `:8-9` "the smallest counterexample produced by the present analysis": hedge on a claim whose evidence is available (S1).
- `:206` "larger-valuation": imprecise, covered in F9.

## Scope conflation

- §8 scope sentence: a statement about the result of a name search (the hits of three strings) is used to support a statement about proof dependency. A hit that names Theorem 8 but depends on nothing (the p. 9 forward reference) is neither a dependency nor in the table, so the two readings of "finds only" diverge (F1).
- §8 caveat: three status phrases carry the limited meaning; "Values correct" in the S₄ row is a fourth phrase with a correctness reading and no support in the note for k = 1 (F2).
- Matrix row 18: bookkeeping label on a table that contains proved statements (F4).
- §4.2 versus §11: a reading and a fact (F5).
- `:571-580`: the Lean claim is correctly scoped to Lemma 1.1; the note says the full correction is not Lean-verified. No conflation.

## Lean sorry graph

- `ModularSchur.no_valid_partition_of_ge_m` (`lean/ModularSchur/IntegerBridge.lean:171`) and `ModularSchur.schurMod_is_greatest` (`:183`). Static check only: the file and its two imports (`ModularSchur.Basic`, `ModularSchur.Partition`) contain no `sorry`, `native_decide`, `axiom` declaration, `unsafe`, `implemented_by` or `extern`. `schurMod_is_greatest` calls the first declaration and `Nat.le_findGreatest`.
- Axiom lists were not re-measured (no `lake`, no `lean` run). `ModularSchur/PublicAxiomAudit.lean` does not mention either declaration.

## Underclaims

- S2 (counterexamples at every prime and every i ≥ 3) and S3(c) (strict non-minimality of Case 3 for i ≥ 3).
- S1 (minimality of the counterexample at (2,3,8,3), hedged).
- Case 3 conclusion: now stated as following from Corollary 6.2, which closes the earlier RESTATE.
- The note's Lean paragraph and the Open rows (lower-color range; full Lean formalization) were not contradicted by anything I found in `lean/ModularSchur` by name. I did not search the Lean tree for a statement of Theorem 6.1; the earlier report did and found none.

## Strengthen candidates

S1, S2 and S3 above. Sharpness of k = i(p − 1) is not claimed by the note and is not a finding; for information, exact S₈(2,ℓ) = 3 < 7 for the tested ℓ.

## Label drift

No base commit was supplied and no git command was run (the checkout is shared). Not assessed.

## Computation record

All code is my own, stdlib only, run as `nice -n 19 uv run --no-project python -I <script>` from a scratch directory. The scripts and extracts were deleted at the end of the audit, so this section is the record. None of it proves a general claim.

**(a) Checker validation** (EMPIRICALLY VERIFIED, scope below). Three independent tests that a set C is ℓ-sum-free modulo m: iterated Minkowski sumset on bitmasks, binary-exponentiation sumset, and the literal definition over all multisets of ℓ summands (run when the multiset count is at most 200000). Differential test over every non-empty subset of [1,4] with ℓ ∈ {2,3,4,5,6,8} (m = 4), of [1,8] with ℓ ∈ {2,3,4,5,7,8,9,10,12} (m = 8), and of [1,9] with ℓ ∈ {2,3,4,5,8,9,10} (m = 9): 5962 tests, 0 disagreements, 289 safe and 5673 unsafe outcomes, so the checkers return both answers. Known-instance oracle: exact S₈(k,ℓ), k = 1, …, 8 and ℓ = 2, …, 8, computed with integers up to 9 (so the cap is not assumed) agrees with all 56 cells of the grid in `docs/phase2-S8-table.md`, with 0 mismatches.

**(b) S₈(3,8) = 7** (EMPIRICALLY VERIFIED, scope: modulus 8, ℓ = 8). Full 3^N enumeration with the multiset test for N = 1, …, 9: the number of valid colorings (with color names) is 3, 6, 12, 6, 6, 6, 6 for N = 1, …, 7 and 0 for N = 8 and N = 9. The only valid partition of [1,7] into at most 3 classes, up to color names, is {1,3,5,7}, {2,6}, {4}.

**(c) Printed Theorem 8 versus exact S₈** (EMPIRICALLY VERIFIED, scope: ℓ ∈ {8,10,12,14}, k = 1, …, 8). For each (ℓ,k) the set of values given by the applicable printed branches was computed and has one element. Exact values 1, 3, 7, 7, 7, 7, 7, 7; printed 1, 3, 5, 7, 7, 7, 7, 7; the single mismatch is k = 3 for all four ℓ. Also exact S₁₆(4,16) = S₁₆(4,18) = 15, printed 7.

**(d) S₄** (EMPIRICALLY VERIFIED, scope: ℓ ∈ {2,4,…,12}, k = 1, …, 6). Exact 1, 3, 3, 3, 3, 3 for every ℓ. For ℓ ≥ 4 (the printed hypothesis ℓ ≥ 3 with ℓ even) the applicable printed values are {1}, {3}, {3}, … ; at k = 2 the middle and final branches both apply and both give 3.

**(e) S₉, informational** (EMPIRICALLY VERIFIED, scope: ℓ ∈ {8,11,12,14}, k = 1, …, 5). Exact 1, 2, 5, 8, 8; equal to the printed values. Not a claim of the note.

**(f) The classes C_{j,r}** (EMPIRICALLY VERIFIED, scope: all 27 prime powers q ≤ 64, every ℓ with 2 ≤ ℓ ≤ 3q).
- The classes were built from the definition (6.1). Checks: they partition [1, q − 1]; there are exactly i(p − 1) of them, all non-empty; the index set is {(j,r): 0 ≤ j ≤ i − 1, 1 ≤ r ≤ p − 1}.
- 1893 instances with p ∤ (ℓ − 1): every class ℓ-sum-free, 0 failures; the iterated and binary-exponentiation sumsets agree on all 2178 instances.
- Negative control: 285 instances with p | (ℓ − 1). In all 285 the singleton classes {r·p^{i−1}} fail, as the singleton criterion predicts, and in fact every class fails. The checker therefore does fail.
- Literal multiset cross-check on 176 small (class, ℓ) cases with q ≤ 9, ℓ ≤ 9: 0 disagreements.
- Proof invariant (6.2): 8100 random (x₁, …, x_ℓ, y) tuples from random classes, 0 violations of x₁ + ⋯ + x_ℓ − y ≡ (ℓ − 1)p^j r (mod p^{j+1}).
- Spot checks beyond 64: q = 81, 125, 128, 243, 343 with ℓ from q − 1 to q + 3 (p ∤ ℓ − 1): all classes safe.

**(g) Pairs in §4.3 and §7.1** (EMPIRICALLY VERIFIED, scope: prime powers q = p^i ≤ 64 with i ≥ 2, all unordered pairs of distinct multiples of p in [1,q], ℓ ∈ {q−1, q, q+1, q+2, 2q−1, 2q} with p ∤ (ℓ − 1)): 2303 pairs. A number t ∈ [0,ℓ] with (ℓ − t)a + tb ≡ a (mod q), where a is the element of smaller or equal valuation, exists exactly when the pair does not lie in one class C_{j,r}; and the two-element set {a,b} is ℓ-sum-free exactly when it does. 0 mismatches.

**(h) Case 3 inequality** (EMPIRICALLY VERIFIED, scope: primes p < 60, 1 ≤ i ≤ 14). The identity p + p^{i−1} − 2 = (p − 1) + (p − 1)·Σ_{e=0}^{i−2} p^e (empty sum at i = 1) and the inequality ≥ i(p − 1) hold in every case; equality occurs exactly for i ∈ {1, 2}.

**(i) General-p counterexamples** (EMPIRICALLY VERIFIED, scope: primes p ≤ 13, p^i ≤ 5000, ℓ the least admissible value ≥ p^i − 1 with p ∤ (ℓ − 1)). At k = i(p − 1) the printed value is a single number and differs from p^i − 1 exactly for i ≥ 3. Examples: (2,3,3,8): 5 versus 7; (3,3,6,26): 14 versus 26; (5,3,12,124): 44 versus 124.

**(j) Source and PDF checks**: `pdftotext -layout` of the source (SHA-256 verified, 19 pages) split by page header; search of every occurrence of "Lemma 2", "Theorem 8", "Corollary 8" (and the grouped form "Corollaries 2, 5, 8"), of "Lemma 1" and of "Corollary 6/7"; `pdftotext` (raw and layout) and `pdftoppm` renders of the note's PDF at 80 dpi for pages 11–17; `docs/references/chappelon-etal-2013.pdf` §1.1; `scripts/publish-public.sh` allow-list for `docs/phase2-S8-table.md`.

**Not checked**:
- The axiom lists of the two Lean declarations (no Lean run), the transitive dependencies of `IntegerBridge.lean` beyond a text search of three files, and the public repository's copy of the file (no `gh api`, by instruction).
- The DOI and arXiv number of [1] (no fetch).
- The numerical statements of Theorems 9 and 10, and S₈ and S₉ beyond the instances in (c) and (e).
- `scripts/publish-public.sh --dry-run` and `scripts/check-public-release.sh` (not part of this task).
- The git history and diff of the note.
- The 2026-10-11 report, which I did not read.
- The source's content beyond the name search for hidden dependencies stated in F1: I read the prose between Lemma 1 and Lemma 2 and the Section 7 and Section 8 introductions; a dependency expressed without naming Lemma 2, Theorem 8 or Corollary 8 and without a descriptive sentence would not have been found.

**Process notes**: all computation ran through `uv run --no-project python -I`. One Bash call ran `python3 --version` (system Python, version query only, no script and no computation); nothing else touched system Python. No existing file was edited; the only repository file created is this report. No git command and no `lake` or `lean` run. The scratch directory was deleted at the end.

## Required before CERTIFIED

Blocking (the task's rule: CERTIFIED needs every finding OK):

1. F1: make the §8 scope sentence accurate. Add the p. 9 forward reference to the Introduction and Concluding Remarks row, mention the p. 14 outline, and list Corollary 7 with Lemma 1 and Corollary 6; or reword the sentence so it does not claim exhaustiveness.
2. F2: reword the S₄ row (`:552`) so that the k = 1 value is attributed to the source's Case 1 or Theorem 6 and is not asserted as verified here, or add "values correct" to the caveat's list.
3. F3: justify the last inequality in the Case 3 row (the sum has i − 1 terms, each at least 1, and is empty at i = 1).
4. F4: add a matrix row or evidence cell for §4.1, and reword row 18 so its label does not cover the proved statements in §8.
5. F5: attach "on the reading in §4.2" to the diagnosis at `:626-629`, and reword `:35`.

Unchecked in this pass and blocking under the task's rule (it exempts only RESTATE and STRENGTHEN CANDIDATE findings and the unchecked reference identifiers). No edit to the note clears it:

- F14: measure the axiom lists of `ModularSchur.no_valid_partition_of_ge_m` and `ModularSchur.schurMod_is_greatest` (`#print axioms`) in a session allowed to run Lean. Matrix row 10 is a "done" PROVEN (Lean) row that this pass did not verify.

Non-blocking (the task's rule: RESTATE, STRENGTHEN CANDIDATE and the unchecked reference identifiers do not block):

- S1: minimality of (2,3,8,3), hedged in the abstract.
- S2: counterexamples at every prime p and every i ≥ 3 (k = i(p − 1), u = (i − 1)(p − 1) + 1); my argument needs an audit before the note states it.
- S3: Lemma 1.1 and Theorem 6.1 without ℓ ≥ 2; strict non-minimality of the Case 3 threshold for i ≥ 3.
- F16 (the earlier report's F19): the DOI and arXiv number of [1], via a registry entry or an archived arXiv PDF with a Crossref or publisher record.
