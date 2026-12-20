# Math Skeptic Audit: DSWH25 prime-power correction note (third pass of 2026-12-19)

**Target**: `docs/paper/dswh25-prime-power-correction-note-draft.md`
(SHA-256 `2636eeea77e7c6987f05693c18c70cdc83e631fd71a5a28fd615ec846a063669`,
660 lines, committed in `0ba54b0c4` (2026-12-19 20:09:51 -0800); `git status`
shows the file unmodified, and the digest was the same at the start and at the
end of this audit). The paired PDF
`docs/paper/dswh25-prime-power-correction-note-draft.pdf` (18 pages, same
commit) is byte-identical to the committed one.
**Source**: `docs/references/dorville-etal-2025.pdf` (SHA-256
`d76426b767d55d6f567d8a238137f90a70d4ca6f251a4fda084f142457813388`, equal to the
digest printed in the note at `:593-595`; `pdftotext -layout`, 19 pages).
**Date**: 2026-12-19
**Verdict**: NEEDS WORK
**Claims audited**: 33 ledger rows (25 confirmed, 0 downgraded, 0 upgraded,
0 to restate, 3 to clarify [F1-F3, all blocking], 5 strengthen candidates
[S1-S5, none blocking])

Line numbers are lines of the Markdown target unless a file is named. Source
page numbers are the journal page numbers printed in the source PDF. Order of
work: I read the note in full and audited it before I opened any earlier
report; I read the two 2026-12-19 reports and skimmed the 2026-10-11 report
afterwards, and took each earlier finding's status from the current text.

## Summary

**Can the current note be CERTIFIED? No.** The mathematics holds: I found no
mathematical error, every proof step of the four headline claims, Lemma 1.1,
Lemma 3.1, Theorems 5.1 and 6.1, Corollary 6.2 and Sections 4, 6, 7 re-derives,
every quotation of the source matches the archived PDF, my own exhaustive
computations agree with the note, the two Lean declarations depend only on
`propext`, `Classical.choice`, `Quot.sound` (measured, no `sorryAx`), and the
DOI and arXiv number of reference [1] are now confirmed by metadata lookups.
The verdict is NEEDS WORK because three wording items in Section 8 are not OK,
and under the task's rule every finding other than a STRENGTHEN CANDIDATE or an
unchecked bibliographic identifier blocks:

- **F1** (new wording, added after the second report): the Section 8 row
  "Forward reference at the end of Section 2 (p. 9)" gives the wrong section.
  The sentence is on p. 9 in Section 5, right after Lemma 1; Section 2 of the
  source ends on p. 6.
- **F2**: the Section 8 scope sentence says the table lists the statements that
  "cite or describe" Theorem 8, Lemma 2 or Corollary 8. The unnamed
  announcement on p. 10 ("it would be ideal to find exact values ... We will be
  able to do so when l is large enough") describes Theorem 8 and has no row,
  although it is overstated for the same reason as the Introduction row.
- **F3** (new wording): the sentence that sorts the Section 8 entries into
  "proved fact" and "dependency checks" omits proved content of the S₄ row
  (value 3 for k ≥ 2 "also follows from Corollary 6.2") and of the Example 1
  row (the pair {2,6}, the safe class {1,3,5,7}, the upper bound by Lemma 1.1),
  and the matrix row "Downstream dependency entries" (`:629`), which the second
  report asked to be reworded, is unchanged.

None of the three touches Claims 1-4. All three are repaired by local edits to
Section 8 (suggested wording below). Because certification attaches to one
pinned text, the repair creates a new text; a scoped re-audit of that diff
would be needed, and I expect it to reach CERTIFIED if the edits are as
suggested and nothing else changes.

Largest overclaim risk: the Section 8 scope and classification sentences
(F2, F3), not any mathematical label. Largest underclaim: Corollary 6.2 with
(2.1) gives a counterexample to the printed middle branch at every prime p and
every i ≥ 3, while Section 6.2 states p = 2 only (S2); S1-S5 are listed
as STRENGTHEN CANDIDATES and are not to be added to the note.

## Claim ledger

Labels: PROVEN-P = PROVEN (pen-and-paper); PROVEN-L = PROVEN (Lean);
EV = EMPIRICALLY VERIFIED; SRC = checked against source (bookkeeping, no
mathematical claim).

| ID | Location | Claim | Stated label | Supported label | Verdict |
|----|----------|-------|--------------|-----------------|---------|
| L1 | `:22-26`, `:104-130` | Claim 1: the printed middle branch gives S₈(3,8)=5; side conditions of the branch | SRC (matrix 1) + PROVEN-P (matrix 2) | SRC for the transcription (matches p. 11), PROVEN-P for the arithmetic | OK |
| L2 | `:27-29`, `:295-340` | Claim 2: Lemma 2(2) is false; {2,6} satisfies its hypotheses at (2,3,8) and is 8-sum-free mod 8 | PROVEN-P | PROVEN-P, EV (exhaustive) | OK |
| L3 | `:30-31`, `:344-381` | Claim 3: S₈(3,8)=7 | PROVEN-P | PROVEN-P, EV (exhaustive) | OK |
| L4 | `:32-33`, `:406-451` | Claim 4: Theorem 6.1, Corollary 6.2 | PROVEN-P | PROVEN-P, EV | OK |
| L5 | `:63-79` | Lemma 1.1; "equation (2) of [1], with the same argument" | PROVEN-P (+ PROVEN-L form, §9) | PROVEN-P; attribution matches [1] §1.1 p. 3 | OK |
| L6 | `:136-173` | Lemma 3.1 and its two cases | PROVEN-P | PROVEN-P | OK |
| L7 | `:177-226` | §4.1 setup, relabeling, j₁<i, (4.1), (4.2), the two directions | PROVEN-P | PROVEN-P | OK |
| L8 | `:228-265` | §4.2 the printed sentence, the reading, the form of the error | SRC + PROVEN-P | SRC (quotation verbatim), PROVEN-P (the dismissal cannot establish Lemma 2(2)) | OK |
| L9 | `:267-293`, `:496-516` | §4.3 and §7.1 surviving and failed subcases | PROVEN-P | PROVEN-P, EV | OK |
| L10 | `:456-492` | §6.1 modulus-8 coloring; §6.2 infinite family (p=2, i≥3) | PROVEN-P | PROVEN-P, EV | OK |
| L11 | `:518-530` | §7.2 what is not claimed | none | none needed | OK |
| L12 | `:534-541` | §8 scope sentence ("cite or describe") | SRC | SRC, but the listing is not complete as worded | CLARIFY (F2) |
| L13 | `:547` | §8 forward-reference row, "end of Section 2 (p. 9)" | SRC | the section is wrong (Section 5) | CLARIFY (F1) |
| L14 | `:545-546`, `:548-550`, `:554` | §8 rows Lemma 2(1), Lemma 2(2), Case 2, piecewise theorem, Case 1, Theorems 6 and 7 | SRC (+ caveat) | SRC, verified against the PDF | OK |
| L15 | `:551` | §8 Case 3 row, including the inequality p+p^{i-1}-2 ≥ i(p-1) | PROVEN-P (matrix `:628`) | PROVEN-P | OK |
| L16 | `:552`, `:555` | §8 Corollary 8 and Theorems 9, 10 rows | SRC (+ caveat) | SRC, verified | OK |
| L17 | `:553` | §8 Example 1 row | SRC + PROVEN-P (matrix `:627`) | SRC + PROVEN-P | OK |
| L18 | `:556`, `:558`, `:559` | §8 Introduction/Concluding, S₈/S₉ and Problem 1 rows | SRC / PROVEN-P | as stated | OK |
| L19 | `:557` | §8 S₄ row (content) | SRC + PROVEN-P (k≥2) | k≥2 PROVEN-P by Corollary 6.2; k=1 attributed to the source | OK (its classification: F3) |
| L20 | `:561-569`, `:629` | caveat sentence, and matrix row "Downstream dependency entries" | SRC | the sorting of entries is incomplete | CLARIFY (F3) |
| L21 | `:537-538` | "the proof of Theorem 10 also lists Corollary 8 among the results it needs (p. 14)" | SRC | SRC, verified | OK (F4) |
| L22 | `:573-577` | SAT run in `docs/phase2-S8-table.md` produced (5.1) | SRC | SRC, entry found | OK |
| L23 | `:579-588` | Lean declarations, axioms | PROVEN-L | PROVEN-L, measured | OK |
| L24 | `:602-631` | completion matrix (21 rows) | convention at `:602-607` | rows verified; row 629 see F3 | OK |
| L25 | `:35-36`, `:635-640` | diagnosis qualified "on the reading of Section 4.2" | none | accurate | OK |
| L26 | `:10-11` | abstract: "identify the failed inference in Lemma 2(2)" | none | the dismissal is false whatever its motive (§4.4-4.5) | OK |
| L27 | `:652-660` | references [1], [2] | SRC | SRC; DOI and arXiv number now confirmed | OK |
| L28 | `:4`, commit `0ba54b0c4` | date line without "draft" | none | the commit changes that line only (md and PDF text) | OK |
| L29 | `:8-9` | "smallest counterexample produced by the present analysis" | implicit | true as hedged; unhedged minimality is checkable | STRENGTHEN CANDIDATE (S1) |
| L30 | `:477-492` | counterexamples proved for p=2 only | none | the same route works at every prime and i≥3 | STRENGTHEN CANDIDATE (S2) |
| L31 | `:63-65`, `:406-408` | Lemma 1.1 stated for m≥2, ℓ≥2; Theorem 6.1 for ℓ≥2 | PROVEN-P | the proofs use m≥1, ℓ≥1 only; [1] states eq. (2) for all positive m, ℓ | STRENGTHEN CANDIDATE (S3) |
| L32 | `:551` | "does not assert that its stated color threshold is minimal" | none | the threshold is strictly larger than i(p−1) for i≥3 | STRENGTHEN CANDIDATE (S4) |
| L33 | `:508-516` | "not a classification of all two-element safe sets" | none | 7.1 with Theorem 6.1 classifies safe pairs of valuation ≥1 | STRENGTHEN CANDIDATE (S5) |

## Findings

Column "Blocks?" applies the task's rule: only STRENGTHEN CANDIDATE findings
and a bibliographic identifier that cannot be checked even with the library
and the allowed metadata lookups are non-blocking.

| Finding | Verdict | Blocks CERTIFIED? |
|---|---|---|
| F1 §8 forward-reference row names the wrong section | CLARIFY | Yes |
| F2 §8 scope sentence: "cite or describe" is not matched by the table | CLARIFY | Yes |
| F3 §8 caveat sentence and matrix row `:629` mis-sort proved content | CLARIFY | Yes |
| F4-F19 (Claims 1-4, Lemma 1.1, §4, §6.2, §8 other rows, §9, matrix, qualifiers, references, date) | OK | no finding |
| S1-S5 | STRENGTHEN CANDIDATE | No |

### F1: §8 forward-reference row names the wrong section
- **Pass**: negative
- **Location**: `:547`
- **Quote**: "| Forward reference at the end of Section 2 (p. 9): the matching upper bound for $k\le p-1$ and the case $k\ge p$ “will be proven in Theorem 8” | Follows the status of the cases of Theorem 8 | ..."
- **Stated label**: SRC (matrix row `:629`, "Checked against source"); the matrix convention at `:605-607` defines this label as "a statement was compared with the archived journal PDF"
- **Evidence present**: `pdftotext -f 9 -l 9` of the source. Page 9 starts inside the proof of Theorem 7 (Section 4, "Establishing S₆(k,l)"), then Section 5, "S_m(k,l) when m is a Prime Power", begins on the same page, followed by Lemma 1. The quoted sentence is: "The above lemma gives rise to a nice lower bound for S_{p^i}(k,l) when k ≤ p−1. The matching upper bound and the case where k ≥ p will be proven in Theorem 8." It sits between Lemma 1 and Corollary 6 (the second report states the same position). Section 2 ("Some General Results for S_m(k,l)") runs from p. 4 to p. 6; Section 3 begins on p. 6. The page (9), the quoted words and the row's content (the k ≤ p−1 bound is Case 1, the case k ≥ p splits between Case 2 and Case 3) are all right. Only "end of Section 2" is wrong.
- **Actual label**: SRC with a wrong location
- **Verdict**: CLARIFY
- **Reason**: The row is a location claim about the source that the archived PDF contradicts. The wording was added after the second report (that report found the sentence missing from the table; the added row mislocates it), so no earlier audit saw it. A "checked against source" row with a wrong section is not accurate bookkeeping.
- **Path forward**: Replace "at the end of Section 2 (p. 9)" by "in Section 5, after Lemma 1 (p. 9)". Nothing else in the row changes.

### F2: §8 scope sentence says "cite or describe", and one description has no row
- **Pass**: negative
- **Location**: `:534-541`; compare the abstract `:15-17`
- **Quote**: "The table lists the statements of the 2025 paper that cite or describe Theorem 8, Lemma 2 or Corollary 8, found by reading the source and by a text search for those names;" and, in the abstract, "We finish with a claim-by-claim account of which parts of the 2025 paper are affected and which are not."
- **Stated label**: SRC
- **Evidence present**: I ran a whitespace-normalized search of the source, page by page, for "Theorem 8", "Lemma 2" and "Corollary 8" (including "Corollaries 2, 5, 8"). It gives hits on pp. 3, 9, 10, 11, 12, 13, 14, 15 and 18. All of them are covered by a table row or by a sentence of the scope paragraph; the p. 9 hit is covered by the mislocated row of F1. Reading the source also finds statements that describe Theorem 8 without naming it. The clearest is on p. 10, just before Lemma 2: "Since the case for k ≥ p^i − 1 is covered by Corollary 7, it would be ideal to find exact values for S_{p^i}(k,l) for 1 ≤ k ≤ p^i − 2. We will be able to do so when l is large enough." It announces what Theorem 8 delivers (exact values for the whole range k ≤ p^i−2 when l is large). Its status is the same as that of the Introduction row (`:556`, "Overstated as printed"): the middle branch is false, so the promise is not delivered by Theorem 8 as printed. Other unnamed descriptions ("Using these results, we completely determine ... m = 4, 5, 6, and 7", p. 3; "we apply the above general results", p. 13; "some of the general results we have proven thus far", p. 14) concern use of the results, not their content, and are not in question.
- **Actual label**: SRC; the scope sentence reads as a complete listing and the table omits one description
- **Verdict**: CLARIFY. Ruling: the word "describe" in a sentence that claims the result of "reading the source" covers the p. 10 sentence, and the note already lists the p. 9 forward reference for the same reason. If the author means "name", the sentence must say "name" instead.
- **Reason**: The second report's F1 asked for the scope sentence to match the table. The new sentence no longer says "finds only", but "The table lists the statements ... that cite or describe" is still a statement of completeness, and the abstract's "claim-by-claim account" inherits that scope.
- **Path forward**: Either (a) extend the Introduction row to "Introduction (p. 3), the sentence before Lemma 2 (p. 10) and Concluding Remarks (p. 18), describing Theorem 8 as giving the values of S_{p^i}(k,ℓ)", or (b) change "cite or describe" to "name" and add "(statements that describe Theorem 8 without naming it are not listed)". With either edit the abstract sentence at `:15-17` is consistent with Section 8.

### F3: §8 caveat sentence and matrix row `:629` mis-sort proved content
- **Pass**: negative (and the unresolved half of the second report's F4(b))
- **Location**: `:566-569`, `:557`, `:553`, `:629`
- **Quote**: "Entries that assert a proved fact (Lemma 2(2) is false, the middle branch is false, the numerical conclusion of Case 3, the value of $S_8(3,\ell)$) rest on Sections 4 to 6.2; the other entries are dependency checks against the source text."
- **Stated label**: sorts each §8 entry into "proved fact" or "dependency check against the source text"; matrix `:629`: "Downstream dependency entries | Checked against source | done | Section 8 | No"
- **Evidence present**: The S₄ row (`:557`) asserts "The value $3$ for $k\ge2$ also follows from Corollary 6.2, because $i(p-1)=2$". That is a pen-and-paper proof (Corollary 6.2 with i=2, p=2, even ℓ), not a source check, and it has no matrix row. The Example 1 row (`:553`) asserts that the printed claim "fails at the pair {2,6}" (proved in §4.5), that the printed inference does not separate 1,3,5,7 "which lie in the safe class {1,3,5,7}" (proved in Theorem 5.1; matrix row `:627` covers this one), and that "Lemma 1.1 gives the upper bound" (proved). By the sentence's own sorting these entries are "the other entries", i.e. "dependency checks against the source text". The matrix row `:629` still carries only the bookkeeping label for all of Section 8. The second report's F4(b) asked for that row to be reworded; the author's repair was this sentence, and the sentence is incomplete.
- **Actual label**: PROVEN-P for the S₄ k≥2 value and for the proved parts of the Example 1 row; SRC for the rest. The stated sorting under-labels the proved parts.
- **Verdict**: CLARIFY (minor)
- **Reason**: An under-label on proved content is as much a mismatch as an over-label (skill: an underclaim blocks too). The mathematics in the two rows is right (computation (c) below checks S₄(k,ℓ) = 1, 3, 3 for k = 1, 2, 3 and ℓ = 4, 6, 8, 10, and S₈(4,8)=7).
- **Path forward**: In `:566-569` extend the parenthesis to "(…, the value of $S_8(3,\ell)$, the value $3$ of $S_4(k,\ell)$ for $k\ge2$, and the facts about $\lbrace 2,6\rbrace $, $\lbrace 1,3,5,7\rbrace $ and $S_8(4,8)=7$ in the Example 1 row)" and replace "the other entries" by "the remaining parts of the entries". Add a matrix row "Section 8: value 3 of S₄ for k≥2 and the Example 1 upper bound | PROVEN (pen-and-paper) | done | Section 8, S₄ and Example 1 rows | No", or fold both into the row at `:628`/`:627`. Leave `:629` as it is if the sentence is repaired.

### F4: "the proof of Theorem 10 also lists Corollary 8 ... (p. 14)"
- **Pass**: negative
- **Location**: `:537-538`
- **Quote**: "the proof of Theorem 10 also lists Corollary 8 among the results it needs (p. 14)"
- **Stated label**: SRC
- **Evidence present**: The source, p. 14, opening of Section 7 (before the statement of Theorem 10): "Since the proof is rather technical, we briefly outline it here. ... In particular, we will need Corollaries 2, 5, 8, and Theorem 5." The proof proper cites "By Corollary 8" on p. 15.
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The passage is the outline of the proof of Theorem 10, it is on p. 14, and it lists Corollary 8. The wording "lists" is accurate; the proof itself is on p. 15, which the Theorems 9 and 10 row (`:555`, "They invoke Corollary 8") does not contradict.
- **Path forward**: none.

### F5: Claim 1 and the transcription of Theorem 8
- **Location**: `:22-26`, `:83-130`
- **Quote**: "The printed middle branch of Theorem 8 in D'orville--Sim--Wong--Ho (2025, pp. 11--12) gives $S_8(3,8)=5$."
- **Stated label**: SRC (transcription) and PROVEN-P (arithmetic), matrix rows `:611-612`
- **Evidence present**: Source p. 11: "Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and the three branches "k, if 1 ≤ k ≤ p − 1 and i ≥ 1", "up − 1, if k = p + (u − 2), i ≥ 2 and 2 ≤ u ≤ p^{i−1}", "p^i − 1, if k ≥ p + (p^{i−1} − 2) and i ≥ 1". (2.1) matches. At (p,i,ℓ,k)=(2,3,8,3): u=3, 2≤3≤4, k=3 is above k≤1 and below k≥4, so the single value is 3·2−1=5 (`:122-125`). The proof of Theorem 8 runs to p. 12, so "pp. 11-12" is right.
- **Actual label**: SRC and PROVEN-P
- **Verdict**: OK
- **Reason**: Transcription, arithmetic, side conditions and pages agree with the PDF.
- **Path forward**: none.

### F6: Claim 2, Lemma 2(2) is false
- **Location**: `:27-29`, `:177-190`, `:295-340`
- **Quote**: "Thus $\lbrace 2,6\rbrace $ is $8$-sum-free modulo $8$. This single set disproves the published Lemma 2(2)."
- **Stated label**: PROVEN-P
- **Evidence present**: Lemma 2 as printed (p. 10): "Let p be a prime and a, b, i, l ∈ Z+. Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and part 2 "If gcd(k1, p) = 1 = gcd(k2, p), a = k1 p^{j1}, b = k2 p^{j2} where j1, j2 ≥ 1, and 1 ≤ a < b ≤ p^i, then a and b do not belong to the same l-sum-free set modulo p^i." All hypotheses hold at (2,3,8,2,6). Eight summands from {2,6} with r sixes sum to 16+4r, residue 0 for r even and 4 for r odd, disjoint from the targets 2, 6. Independently, my exhaustive search over the source-admissible elements {2,4,6,8} at (2,3,8) finds exactly one 8-sum-free pair, {2,6}.
- **Actual label**: PROVEN-P (also EV)
- **Verdict**: OK
- **Reason**: Complete; repetition is handled by the count r.
- **Path forward**: none.

### F7: Claim 3, S₈(3,8)=7
- **Location**: `:344-381`
- **Quote**: "Lemma 1.1 with $m=8$ gives $S_8(3,8)\le7$."
- **Stated label**: PROVEN-P
- **Evidence present**: Upper bound Lemma 1.1; lower bound (5.1): C₁={1,3,5,7} (eight odd summands give an even sum; reduction modulo 8 keeps parity), C₂={2,6} (§4.5), C₃={4} (8·4≡0≢4). My exhaustive backtracking, testing every N from 0 to 14 without assuming monotonicity, finds valid partitions into at most 3 classes exactly for N = 0..7. The 8-fold sumset residues are {0,2,4,6}, {0,4} and {0}.
- **Actual label**: PROVEN-P (also EV)
- **Verdict**: OK
- **Reason**: Complete.
- **Path forward**: none.

### F8: Claim 4, Theorem 6.1 and Corollary 6.2
- **Location**: `:406-451`
- **Quote**: "If $p\nmid(\ell-1)$, every class $C_{j,r}$ in (6.1) is $\ell$-sum-free modulo $p^i$."
- **Stated label**: PROVEN-P
- **Evidence present**: Each summand and the target are p^j(r+pq), so each is ≡ p^j r mod p^{j+1}; the difference x₁+…+x_ℓ−y ≡ (ℓ−1)p^j r mod p^{j+1}; p∤(ℓ−1)r makes this nonzero; j+1≤i. Classes partition [1,p^i−1] and number i(p−1); Lemma 1.1 gives the reverse inequality. Computation (b): all classes ℓ-sum-free on 302 admissible (p,i,ℓ) triples; exhaustive S at k=i(p−1) on 14 tuples (valid partition of [1,m−1], none of [1,m]).
- **Actual label**: PROVEN-P (also EV)
- **Verdict**: OK
- **Reason**: Complete; no use of ℓ≥p^i−1, as the note says at `:453-454`.
- **Path forward**: none.

### F9: Lemma 1.1 and its attribution to [1]
- **Location**: `:63-79`
- **Quote**: "This bound is equation (2) of [1], with the same argument; the proof is repeated here so that the note is self-contained."
- **Stated label**: PROVEN-P
- **Evidence present**: [1] §1.1, p. 3 (both the EJC PDF `docs/references/chappelon-etal-2013.pdf` and the arXiv version in the library, corpus `cmd13`): "since m + . . . + m ≡ m mod m, a l-sum-free set of integers modulo m does not contain the integer m. Therefore, we have Sm(k, l) ⩽ m − 1. (2)". The note's proof covers every N ≥ m, then concludes about the largest N. The definition attributed to [1, Section 1.1] (largest n such that {1,…,n} has a k-partition into l-sum-free sets modulo m, repetition allowed) matches; "empty colors are allowed" is stated explicitly in the DSWH25 definition (p. 2, "some of the Si could be empty sets") and is needed for [1]'s Theorem 1.1 (S₂(k,l)=1 for every k).
- **Actual label**: PROVEN-P
- **Verdict**: OK
- **Reason**: Equation number, argument and definition match. See S3 for the unused hypotheses.
- **Path forward**: none.

### F10: §4.1-4.2, the reconstruction and the reading
- **Location**: `:177-265`
- **Quote**: "Indeed, an integer in $[1,p^i]$ with valuation $i$ must be $p^i$, leaving no distinct larger-valuation element in that interval." and "This note reads the divisibility $p\mid k_1(\ell-1)$ as derived from the existence of a solution of the source congruence, so that the printed argument shows that no solution exists in this case."
- **Stated label**: PROVEN-P (relabeling, (4.1) and (4.2) imply each other for integer t); SRC (the quotation); the diagnosis is flagged as a reading
- **Evidence present**: (4.1) is the source's congruence (2) (p. 10). With a=k₁p^{j₁}, b=k₂p^{j₂}: b−a=p^{j₁}(k₂p^{j₂−j₁}−k₁), a(1−ℓ)=p^{j₁}k₁(1−ℓ), modulus p^i=p^{j₁}p^{i−j₁}, so (4.1) and (4.2) hold for the same integers t (computation (b): the two congruences have identical solution sets for t in 0..2m on all tested pairs). If j₁=i then every element of [1,p^i] of valuation at least i is p^i, so no distinct partner exists; "larger-valuation" is loose for the case j₂=j₁=i, which the first half of the sentence ("must be p^i") covers. The printed sentence is quoted verbatim (source p. 10, with l typeset as ℓ). The printed text says "we must have k1 (l − 1) ≡ 0 (mod p)" and does not mention a solution; the note marks "a solution" as its own reading. The source's own text says only "We may assume that i ≥ j2 ≥ j1", with a later use of a<b that the note's relabeling remark repairs.
- **Actual label**: PROVEN-P and SRC
- **Verdict**: OK
- **Reason**: Quotation exact, reading flagged. The dismissal "this case cannot occur" is false whatever motivated it, because §4.4-4.5 exhibit the case (A=2 at a=2, b=6).
- **Path forward**: none.

### F11: §4.3 and §7.1
- **Location**: `:267-293`, `:496-516`
- **Quote**: "It fails exactly where two numbers have the same valuation and the same normalized nonzero residue modulo $p$."
- **Stated label**: PROVEN-P
- **Evidence present**: j₂>j₁ gives A≡−k₁≢0 (mod p), a unit modulo p^{i−j₁}, so Lemma 3.1 gives t in [0,p^{i−j₁}) with p^{i−j₁}≤p^{i−1}≤p^i−1≤ℓ. j₂=j₁ gives A=k₂−k₁, a unit exactly when k₁≢k₂ (mod p), otherwise divisible by p with B a unit, so no solution. A pair containing p^i falls under j₁<j₂. Computation (b): on 3493 source-admissible pairs (p∈{2,3,5}, i∈{2,3}, ℓ from p^i−1 to p^i+11, p∤ℓ−1) a t in [0,ℓ] exists exactly when the pair is not inside one class C_{j,r}, and the pair is ℓ-sum-free exactly when it is inside one class.
- **Actual label**: PROVEN-P (also EV)
- **Verdict**: OK
- **Reason**: Hypotheses are stated where used (§4.3, §7.1); Theorem 6.1's weaker hypothesis is stated separately.
- **Path forward**: none. See S5.

### F12: §6.2 infinite family
- **Location**: `:477-492`
- **Quote**: "For $i\ge3$, $2^i-1>2i-1$. Hence (6.4) and (6.5) disagree for every such $i$ and $\ell$."
- **Stated label**: PROVEN-P
- **Evidence present**: p=2, k=i: the middle branch has u=i, 2≤i≤2^{i−1} for i≥3; k=i is below the third branch's threshold 2^{i−1}; Corollary 6.2 gives 2^i−1 for even ℓ≥2^i−1. Computation (b): valid i-colorings of [1,2^i−1] for i=3..8 and several even ℓ≥2^i−1. At modulus 8, exact S₈(3,ℓ)=7 for even ℓ=8..18 against printed 5.
- **Actual label**: PROVEN-P, conditional on the transcription (F5)
- **Verdict**: OK
- **Reason**: Complete.
- **Path forward**: none.

### F13: §8 rows other than F1-F3 (Case 3 inequality, Example 1, Corollary 8, S₈/S₉, S₄, Lemma 2(1))
- **Location**: `:545-546`, `:548-559`
- **Quote**: "where the sum has $i-1$ terms (none for $i=1$), each at least $1$, so $p+p^{i-1}-2\ge(p-1)+(p-1)(i-1)=i(p-1)$."
- **Stated label**: SRC with the limited-meaning caveat (`:561-565`); the Case 3 conclusion PROVEN-P
- **Evidence present**: Algebra: p+p^{i−1}−2=(p−1)+(p^{i−1}−1); for i≥2, p^{i−1}−1=(p−1)(1+…+p^{i−2}) with i−1 terms each ≥1; for i=1 the second summand is 0. So the threshold is ≥ i(p−1) and Corollary 6.2 applies (Theorem 8's hypotheses give p∤ℓ−1 and ℓ≥2). Checked for all primes below 100 and i≤12. Source checks: Lemma 2(1)'s proof uses (2), gcd(b−a,p^i)=1 and t≤p^i−1≤ℓ and not part 2 (p. 10-11; Lemma 2(1) verified on 47292 pairs); Case 1 cites part 1 only, Case 2 cites part 2 (p. 11); Corollary 8 is "By taking i = 1 in Theorem 8" (p. 12), checked on 155 cells (p∈{2,3,5,7}); Theorems 9 and 10 say "By Corollary 8" (p. 13, p. 15); Theorems 6 and 7 (pp. 6-9) cite neither Lemma 2 nor Theorem 8; Corollary 7 "follows from Theorems 1 and 2, and Corollary 5" (p. 10); S₄ remark and Example 1 are quoted accurately (pp. 12-13); the Introduction (p. 3) and Concluding Remarks (p. 18) quotations and the "ℓ≥7 or ℓ≥8" remark (pp. 12, 18) are right. S₈(3,ℓ)=7 versus printed 5 for even ℓ≥8 (computation (c)). Corollary 8's statement is the i=1 case of Theorem 8 (Case 1 and Case 3), and its values hold on the 155 cells.
- **Actual label**: as stated
- **Verdict**: OK
- **Reason**: Each entry matches the source and the computations. The caveat paragraph (`:561-565`) limits the three phrases it names; the phrases "can be derived" and "the value for k=1 is the source's" are worded as attributions.
- **Path forward**: none (F1-F3 concern the location, the scope sentence and the sorting sentence).

### F14: §9 SAT sentence
- **Location**: `:573-577`
- **Quote**: "A SAT solver run recorded in the project file `docs/phase2-S8-table.md` (the entry for $k=3$ at $\ell=8$; not part of the public export) also produced the coloring (5.1), but no SAT output is needed for the theorem."
- **Stated label**: SRC (bookkeeping)
- **Evidence present**: `docs/phase2-S8-table.md:90`: "`k=3`: `S_8(3,8)=7`; SAT witness at `n=7` is `[1, 2, 1, 3, 1, 2, 1]`; `n=8` exceeds the universal upper bound `m-1=7`." The witness is the partition {1,3,5,7}, {2,6}, {4}. The file is absent from `public/` (find over the six submodule checkouts returns nothing). The k=1..4 entries of the ℓ=8 column (1, 3, 7, 7) equal my exhaustive values.
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The artifact is named and the sentence matches it.
- **Path forward**: none.

### F15: §9 Lean claim and the Lean matrix row
- **Pass**: negative (closure) and positive (statement comparison)
- **Location**: `:579-588`, `:620-621`
- **Quote**: "`ModularSchur.no_valid_partition_of_ge_m` in the file `IntegerBridge.lean` (directory `lean/ModularSchur`) of the repository `mysticflounder/modular-schur`, with the consequence `ModularSchur.schurMod_is_greatest`. Both depend only on the axioms `propext`, `Classical.choice` and `Quot.sound`."
- **Stated label**: PROVEN-L for the cap; the rest explicitly "prose mathematics"
- **Evidence present**: see "Lean sorry graph" for the exact output. Statements: `no_valid_partition_of_ge_m (hm : 2 ≤ m) {ℓ k N : ℕ} (hN : m ≤ N) (P : Fin k → Finset ℕ) (hP : IsValidPartitionNat m ℓ k N P) : False`, and `schurMod_is_greatest (hm : 2 ≤ m) {ℓ k N : ℕ} (hN : ∃ P, IsValidPartitionNat m ℓ k N P) : N ≤ schurMod m k ℓ`. `IsValidPartitionNat` has covers, disjoint, subset ⊆ Ioc 0 N and sumFree; `IsSumFreeIntMod m ℓ S` is `∀ f : Fin ℓ → ℕ, (∀ i, f i ∈ S) → ∀ y ∈ S, (∑ i, f i) % m ≠ y % m`, so repetition is allowed and the classes are "at most k, empties allowed". This is the note's phrase "no k-partition of [1,N] with N≥m is ℓ-sum-free modulo m". The Lean statement is wider than Lemma 1.1 in one respect: it has no hypothesis on ℓ or k. `schurMod` is a `Nat.findGreatest` with cap m−1, so `schurMod_is_greatest` says the cap is lossless; the content is the first declaration, as the note's "with the consequence" says.
- **Actual label**: PROVEN-L
- **Verdict**: OK
- **Reason**: Statements, location and axioms match. Ruling on the matrix phrase "The same cap, for general $m$, in Lean" (`:621`): "general m" means every m≥2 (`hm : 2 ≤ m`), the same range as the preceding row (`:620`, "for every $m\ge2$"), so the phrase is accurate; the Lean theorem additionally allows ℓ<2. Limits of what I measured: (1) "compiles" rests on existing oleans (`IntegerBridge.olean` 2026-12-17) newer than a git-clean source (`IntegerBridge.lean` 2026-10-05, no diff against HEAD, same for `Basic.lean` and `Partition.lean`); I ran no `lake build`, as instructed. (2) Absence of `sorryAx` from the `#print axioms` output is my closure evidence, together with a grep of the three files for `sorry`, `axiom`, `native_decide`, `unsafe`, `implemented_by`, `extern` (no hits). (3) The public-repository identity check compared the local checkout `public/modular-schur` at `7c91cf3` with `lean/ModularSchur/IntegerBridge.lean` (identical, first 199 lines = whole file), not the live remote.
- **Path forward**: none.

### F16: §10 completion matrix
- **Location**: `:602-631`
- **Quote**: "Labels follow one convention. PROVEN (pen-and-paper) means a complete argument in this note with no gap. PROVEN (Lean) means a named Lean 4 declaration that compiles and depends only on the axioms `propext`, `Classical.choice` and `Quot.sound`."
- **Stated label**: n/a
- **Evidence present**: 21 rows. "Checked against source": rows `:611`, `:615`, `:629`. PROVEN (Lean): row `:621`, "No (Lemma 1.1 stands without it)". PROVEN (pen-and-paper): the other 15 "done" rows; each evidence cell points to an argument checked above (the new row `:614` for §4.1 is supported by F10, the row `:628` by F13). Open rows `:630-631` make no claim. No row merges Lean and pen-and-paper. The Example 1 row (`:627`) carries PROVEN for "the printed singleton inference is invalid"; the second report noted that this concerns the derivation, not the vacuous truth of the printed conclusion for [1,8], and the row's evidence (the class {1,3,5,7} is safe, part 1 of Lemma 2 separates only different residues modulo p) supports that reading.
- **Actual label**: all rows supported at their labels
- **Verdict**: OK (the relation of row `:629` to proved content of Section 8 is F3)
- **Reason**: One convention, one label per row, evidence present.
- **Path forward**: none beyond F3.

### F17: "on the reading of Section 4.2" qualifiers
- **Location**: `:35-36`, `:635-640`, `:10-11`, `:170-173`
- **Quote**: "Claims 1 and 2 identify the source and, on the reading of Section 4.2, the logical form of the error." and "On the reading of Section 4.2, the error in the 2025 prime-power formula comes from a reversed use of the linear congruence solvability criterion."
- **Stated label**: none
- **Evidence present**: The two places the second report flagged (F5) now carry the qualifier. The abstract's "identify the failed inference in Lemma 2(2)" does not depend on the reading: the printed dismissal "this case cannot occur" is false (the case occurs at a=2, b=6). Section 3's "the obstruction that the published argument discards" is borne out by the printed words "this case cannot occur".
- **Actual label**: as stated
- **Verdict**: OK
- **Reason**: The reading is flagged wherever the motive of the printed step is asserted.
- **Path forward**: none.

### F18: References [1] and [2]
- **Location**: `:652-660`
- **Quote**: "J. Chappelon, M. P. Revuelta Marchena, and M. I. Sanz Domínguez, “Modular Schur numbers,” *Electronic Journal of Combinatorics* **20**(2) (2013), Paper P61, doi:10.37236/2374, arXiv:1306.5635."
- **Stated label**: SRC
- **Evidence present**: see "Reference check".
- **Actual label**: SRC; all identifiers confirmed
- **Verdict**: OK
- **Reason**: Authors, initials, title, journal, volume 20, issue 2, article P61, year 2013, DOI and arXiv number all agree with the sources named in "Reference check".
- **Path forward**: none.

### F19: date line and commit `0ba54b0c4`
- **Location**: `:4`
- **Quote**: "date: \"December 2026\""
- **Stated label**: none
- **Evidence present**: `git show 0ba54b0c4` changes one line of the Markdown (`date: "December 2026 — draft"` to `date: "December 2026"`); `pdftotext` of the PDF at `d3a875371` and at `0ba54b0c4` differ only in that line; the working PDF is byte-identical to the committed one.
- **Actual label**: n/a
- **Verdict**: OK
- **Reason**: Nothing else changed in that commit.
- **Path forward**: none.

### S1: abstract "the smallest counterexample produced by the present analysis" (STRENGTHEN CANDIDATE, non-blocking)
- **Pass**: positive
- **Location**: `:8-9`
- **Quote**: "At the smallest counterexample produced by the present analysis, the printed formula gives $S_8(3,8)=5$, while the exact value is $S_8(3,8)=7$."
- **Stated label**: implicit; the hedge keeps it accurate
- **Evidence present**: unhedged minimality ((p,i,ℓ,k)=(2,3,8,3) smallest by modulus, then ℓ, then k) looks reachable: the middle branch needs i≥2; modulus 4 has k=2=i(p−1) where the printed value 3 equals the exact value 3 (computation (c)); at modulus 8 the only mismatch among k=1..4 is k=3 (computation (a)). The argument is not in the note and I did not audit it as a proof.
- **Actual label**: n/a
- **Verdict**: STRENGTHEN CANDIDATE
- **Reason**: A new claim; the note asserts nothing false.
- **Path forward**: not to be added.

### S2: counterexamples at every prime p and every i ≥ 3 (STRENGTHEN CANDIDATE, non-blocking)
- **Pass**: positive
- **Location**: `:477-492`
- **Evidence present**: at k=i(p−1) the middle branch applies with u=(i−1)(p−1)+1≤p^{i−1}−1 for i≥3, and prints up−1<p^i−1, while Corollary 6.2 gives p^i−1. Computation (d): for all 22 pairs (p,i) with p≤13, i≥3, p^i≤5000, the single printed value at k=i(p−1) differs from p^i−1 (examples (3,3,6): 14 against 26; (5,3,12): 44 against 124); for i≤2 they agree. This is EV on that scope; my re-derivation of the inequality agrees with the second report's S2 but is not in the note.
- **Verdict**: STRENGTHEN CANDIDATE. **Path forward**: not to be added.

### S3: unused hypotheses in Lemma 1.1 and Theorem 6.1 (STRENGTHEN CANDIDATE, non-blocking)
- **Pass**: positive
- **Location**: `:63-65`, `:406-408`
- **Evidence present**: the proof of Lemma 1.1 uses ℓ≥1 and m≥1 only; [1]'s equation (2) is stated for all positive m, l (§1.1: "Let m be a positive integer ... Sm(k, l) ⩽ m − 1"); the Lean declaration has no ℓ hypothesis (F15). Theorem 6.1's ℓ≥2 is implied by p∤(ℓ−1).
- **Verdict**: STRENGTHEN CANDIDATE. **Path forward**: dropping "ℓ≥2" (and "m≥2") would be a new claim; not to be added. This resolves the second report's F22(a)/S3(a) as a lead only.

### S4: the Case 3 threshold is strictly larger than i(p−1) for i ≥ 3 (STRENGTHEN CANDIDATE, non-blocking)
- **Pass**: positive
- **Location**: `:551` ("This does not assert that its stated color threshold is minimal.")
- **Evidence present**: (p−1)(1+p+…+p^{i−2}−(i−1)) ≥ p−1 for i≥3 and 0 for i≤2 (computation (b)); so the source's threshold p+p^{i−1}−2 exceeds i(p−1) from i=3. The note states only that it does not assert minimality.
- **Verdict**: STRENGTHEN CANDIDATE. **Path forward**: not to be added.

### S5: classification of safe pairs of valuation ≥ 1 (STRENGTHEN CANDIDATE, non-blocking)
- **Pass**: positive
- **Location**: `:508-516`
- **Quote**: "It is not a classification of all two-element safe sets, because some different choice of target or mixture could still create a forbidden relation in other parameter ranges."
- **Evidence present**: under p∤(ℓ−1) and ℓ≥p^i−1, §7.1 (a mixture exists for every pair not inside one class, including pairs with p^i) together with Theorem 6.1 (every class is safe) settles every pair of elements of valuation ≥1: the pair is ℓ-sum-free exactly when both elements lie in one class C_{j,r}. Computation (b) confirms it on 3493 pairs. With the source's Lemma 2(1) (which the note does not prove; its proof is sound and I checked its statement on 47292 pairs) the same holds for every two-element subset of [1,p^i]: a pair with a unit and a non-unit, or two units that differ modulo p, is excluded by Lemma 2(1), and two units congruent modulo p lie in one class C_{0,r}. The sentence quoted is true as written ("all" includes pairs with a unit, which §7.1 does not treat, and the note does not claim the combination); its "because" clause is a hedge about parameter ranges that Theorem 6.1 settles for same-class pairs under the stated hypotheses. I did not rule that clause a finding, since the sentence disclaims the combination rather than asserting a falsehood.
- **Verdict**: STRENGTHEN CANDIDATE. **Path forward**: not to be added; if the author ever wants the combination, state it with its hypotheses and add a matrix row.

## Weasel words

Searched the whole target for the banned prose words (the noun and adjective for interderivability, the phrase for identity of statements, and the two-way-implication abbreviation) and for the proof-context list: clearly, obviously, trivially, "it follows", "one can show", similarly, WLOG, "without loss", presumably, likely, "we believe", "it seems", appears, should, immediately, certainly, easily, simply, essentially, evidently.

- Banned prose words: none.
- `:248` "The coefficient itself can certainly be divisible by $p$." Supported by the explicit instance A=2 at a=2, b=6 (§4.4) and by §4.3 (A divisible by p exactly for same-class pairs). Acceptable; a forward reference would help.
- `:321-322` "It remains possible that some other mixture ... could still make the set unsafe. The next subsection rules that out completely." The hedge is a statement of what §4.4 alone does not show; §4.5 closes it.
- `:385` "natural coloring family", `:459` "just the exact 2-adic valuation layers": descriptive.
- `:510` "could still create a forbidden relation in other parameter ranges": a disclaimer, see S5.
- `:534`, `:552` "should be applied", "should be repaired", "should instead cite": advice about repairing the source, not a proof step.
- `:208` "larger-valuation": imprecise for j₂=j₁=i, covered by the first half of the sentence (F10).

## Scope conflation

- Section 8: the scope sentence (F2) and the sorting sentence (F3) are scope statements about a table; they do not match its contents as worded. No conflation of Lean and pen-and-paper results anywhere: the Lean claim is scoped to the cap, and the note says the full correction is not Lean-verified (`:585-588`).
- Theorem 6.1 and Corollary 6.2 state p∤(ℓ−1) only; §4.3 and §7.1 state both p∤(ℓ−1) and ℓ≥p^i−1 where t≤ℓ is used. No conflation.

## Lean sorry graph

Scratch file (outside the repository), run as `cd lean && lake env lean <scratch>`:

```
import ModularSchur.IntegerBridge
open ModularSchur
#check @ModularSchur.no_valid_partition_of_ge_m
#check @ModularSchur.schurMod_is_greatest
#print axioms ModularSchur.no_valid_partition_of_ge_m
#print axioms ModularSchur.schurMod_is_greatest
```

Exact output:

```
@no_valid_partition_of_ge_m : ∀ {m : ℕ},
  2 ≤ m → ∀ {ℓ k N : ℕ}, m ≤ N → ∀ (P : Fin k → Finset ℕ), IsValidPartitionNat m ℓ k N P → False
@schurMod_is_greatest : ∀ {m : ℕ}, 2 ≤ m → ∀ {ℓ k N : ℕ}, (∃ P, IsValidPartitionNat m ℓ k N P) → N ≤ schurMod m k ℓ
'ModularSchur.no_valid_partition_of_ge_m' depends on axioms: [propext, Classical.choice, Quot.sound]
'ModularSchur.schurMod_is_greatest' depends on axioms: [propext, Classical.choice, Quot.sound]
```

- No `sorryAx` and no custom axiom in either closure. `#print axioms` covers the whole dependency closure (`ModularSchur.Basic`, `ModularSchur.Partition`, Mathlib). A grep of `IntegerBridge.lean`, `Basic.lean`, `Partition.lean` for `sorry`, `axiom`, `native_decide`, `unsafe`, `implemented_by`, `extern` gives no hit; `Lean.ofReduceBool` does not occur.
- `schurMod_is_greatest` calls `no_valid_partition_of_ge_m` and `Nat.le_findGreatest`; `IntegerBridge.lean` is identical to `public/modular-schur/lean/ModularSchur/IntegerBridge.lean` at `7c91cf3`.
- Positive pass: a bounded search of `lean/ModularSchur` and `lean/comparator/Challenge.lean` for a statement of S₈(3,8)=7, the valuation-layer theorem or Corollary 6.2 finds none (`schurMod_eq` gives S_{p^i}(k,ℓ)=p^i−1 only for k ≥ p^i−1, a narrower range). The note's "presently prose mathematics" and the open matrix row stand; the search is bounded and is not a proof of absence.

## Upgrade drift (label drift)

No base commit was supplied. From git: `da017251e` (2026-10-20) to `d3a875371` (2026-12-19) changed the matrix from the single word "Proven" to the convention at `:602-607` and added rows; `d3a875371` to `0ba54b0c4` changed the date line only. No label became stronger without new evidence in the same diff: every row now labelled PROVEN (pen-and-paper) has its argument in the note (checked above), the former "Proven by source audit" rows are "Checked against source", and the Lean row has a named declaration with a measured axiom list. Text added after the second report (that version is not committed; I identify it by comparing the second report's quotations with the current text): the forward-reference row `:547`, the Lemma 2(1) row `:545`, the scope sentence `:534-541`, the S₄ row wording `:557`, the Case 3 inequality wording `:551`, the caveat sentence `:566-569`, the §4.1 matrix row `:614`, and the "on the reading" qualifiers `:35-36`, `:635`. Findings F1-F3 are in that text.

## Computation record

All code is my own, stdlib only, run as `uv run --no-project python -I <script>` from a scratch directory (deleted at the end of the audit, so this section is the record). None of it proves a general statement.

**(a) Exact S_m(k,ℓ)** (EV). The ℓ-fold sumset residues are computed by iterating the Minkowski sum; a set is ℓ-sum-free when no member's residue occurs. Partition search is exhaustive backtracking over color classes (a new class is opened only after the previous ones), testing every N from 0 to m+6 without assuming monotonicity. Results: S₈(3,8): valid partitions exactly for N=0..7, none for N=8..14; classes (5.1) have sumset residues {0,2,4,6}, {0,4}, {0}; among the source-admissible elements {2,4,6,8} at (p,i,ℓ)=(2,3,8) the only 8-sum-free pair is {2,6}; S₈(k,8)=1, 3, 7, 7 for k=1..4 (equal to the ℓ=8 column of `docs/phase2-S8-table.md`). The checker returns both answers (for example {2,4} is unsafe).

**(b) Families** (EV). Theorem 6.1: every class C_{j,r} is ℓ-sum-free on all 302 triples with p∈{2,3,5,7}, i∈{1,2,3}, p^i≤130, 2≤ℓ≤40, p∤ℓ−1; classes partition [1,p^i−1] and number i(p−1). Corollary 6.2 by exhaustive search at k=i(p−1) on 14 tuples ((p,i,ℓ) = (2,2,2), (2,2,4), (2,3,2), (2,3,4), (2,3,6), (2,3,8), (2,3,10), (3,1,2), (3,2,2), (3,2,3), (3,2,5), (5,1,2), (2,4,2), (2,4,6)): [1,m−1] partitionable, [1,m] not. §6.2: i-class valid colorings of [1,2^i−1] for i=3..8 and several even ℓ≥2^i−1. Case 3 inequality for primes below 100 and i≤12. §4.3, §7.1, (4.1) against (4.2): 3493 source-admissible pairs (p∈{2,3,5}, i∈{2,3}, ℓ from p^i−1 to p^i+11, p∤ℓ−1): a t in [0,ℓ] exists exactly when the pair is not in one class; (4.1) and (4.2) hold for the same t in 0..2m; the pair is ℓ-sum-free exactly when it is in one class. Lemma 2(1): 47292 pairs a<b≤p^i with a≢b (mod p), p∈{2,3,5}, i≤3, ℓ from max(2,p^i−1) to p^i+7, p∤ℓ−1: none is ℓ-sum-free.

**(c) Printed values** (EV). S₄(k,ℓ)=1, 3, 3 for k=1, 2, 3 and ℓ=4, 6, 8, 10. S₈(4,8)=7; among the pairs of {2,4,6,8} only {2,6} is safe. S₈(3,ℓ)=7 for ℓ=8, 10, ..., 18. Corollary 8 (i=1): S_p(k,ℓ)=min(k,p−1) on 155 cells (p∈{2,3,5,7}, ℓ from max(2,p−1) to p+8, p∤ℓ−1, k=1..p+1), no mismatch; Case 1 at i=2: 37 cells, no mismatch. One additional S₉ spot check used ℓ values that are ≡1 (mod 3), outside Theorem 8's hypothesis; it was discarded and nothing is reported from it.

**(d) General-p counterexamples** (EV). For primes p≤13 and p^i≤5000, at k=i(p−1) the set of applicable printed values has exactly one element; it differs from p^i−1 for all 22 cases with i≥3 and agrees for i≤2.

**(e) Source search**: `pdftotext -layout` per page of the source (19 pages), whitespace-normalized search for "Theorem 8", "Lemma 2", "Corollary 8" and the grouped "Corollaries 2, 5, 8": hits on pp. 3, 9, 10, 11, 12, 13, 14, 15, 18 (see F2); pages and quotations of all Section 8 rows compared with the text; the source's section headings and page headers used for F1.

**(f) Lean**: see "Lean sorry graph". No `lake build`.

**(g) Git and PDF**: `git log` and `git show` of the four committed versions of the note (SHA-256 `cde4a960…`, `7ef8d4e0…`, `c2563d04…`, `2636eeea…`); text diff of the PDF at `d3a875371` and `0ba54b0c4`; `cmp` of the committed and working PDF.

**Not checked**: `lake build` or a fresh elaboration of `IntegerBridge.lean`; the live remote of `mysticflounder/modular-schur` and `mysticflounder/dswh25-prime-power-correction` (only the local submodule checkouts); the numerical statements of Theorems 9 and 10 and S₉; Theorem 8's printed proof beyond the branches the note cites; the note's PDF beyond the diff against the previous PDF and the spot checks of Section 8 text.

**Process notes**: (1) one Bash call ran bare `python3 --version` (version query only, nothing else); all computation ran through `uv run --no-project python -I`. (2) `git -C` was used in two read-only commands on the project's own repository; one read-only git command (`git log`, `git status`, `git tag`) ran inside each of `public/modular-schur` and `public/dswh25-prime-power-correction`. (3) Network: `curl` to `api.crossref.org/works/10.37236/2374` and `arxiv.org/abs/1306.5635` only, with a generic user agent and no personal data; no publisher full-text page and no PDF download (the library already holds both versions of [1], corpora `crs13-chappelon-revuelta-sanz-2013-modular-schur-numbers-ejc` and `cmd13`; nothing had to be added to the library). (4) No existing file was edited and `lean/` was not modified; the only repository file created is this report. The scratch directory was deleted at the end.

## Reference check

Reference [1], J. Chappelon, M. P. Revuelta Marchena and M. I. Sanz Domínguez, "Modular Schur numbers", Electron. J. Combin. 20(2) (2013), #P61, doi:10.37236/2374, arXiv:1306.5635.

| Item | Local library | Metadata lookup | Result |
|---|---|---|---|
| Title | EJC PDF p. 1: "Modular Schur numbers" | Crossref: "Modular Schur Numbers"; arXiv page: "Modular Schur numbers" | confirmed (case only) |
| Authors | EJC PDF p. 1: Jonathan Chappelon, María Pastora Revuelta Marchena, María Isabel Sanz Domínguez | Crossref: the same three, in this order; arXiv page: the same three | confirmed; initials J., M. P., M. I. right |
| Journal, volume, issue | EJC PDF footer: "the electronic journal of combinatorics 20(2) (2013), #P61" | Crossref: The Electronic Journal of Combinatorics, volume 20, issue 2 | confirmed |
| Article id | footer "#P61" | Crossref article-number "P61" | confirmed |
| Year | EJC PDF: "Published: Jun 30, 2013" | Crossref issued 2013-06-30 | confirmed |
| DOI | not printed in the archived PDF (as the project's `chappelon-etal-2013.md` records) | Crossref `api.crossref.org/works/10.37236/2374` resolves to this title, these authors and the article P61 | confirmed |
| arXiv number | the library holds the arXiv version (corpus `cmd13`) | arXiv abstract page `1306.5635`: title, three authors, submitted 24 Jun 2013, math.CO | confirmed |

What the sources do not give: the arXiv abstract page carries no journal reference and no link to the DOI 10.37236/2374, and the Crossref record carries no arXiv relation. The pairing of the arXiv number with the EJC article therefore rests on the identical title, authors and abstract (the library holds both versions; the passage with equation (2) is the same in both), not on an explicit cross-reference. The identifiers are not in `docs/references/references.json` (40 entries, none for [1] or [2]); that is a registry omission, not an error in the note.

Attribution to [1] checked in the source: Lemma 1.1's bound is [1]'s equation (2) in §1.1 (p. 3), proved there by the same argument ("since m + . . . + m ≡ m mod m, a l-sum-free set of integers modulo m does not contain the integer m"); the definition of S_m(k,ℓ) cited to "[1, Section 1.1]" is in §1.1 (p. 3). Reference [2]: the archived PDF gives "#A62 INTEGERS 25 (2025)", the title "Modular generalizations of Schur numbers" and the authors Jourdan D'orville, Kai An Sim, Kok Bin Wong, Chee Kit Ho, matching the note's initials; the URL is the one the project record names. I did not look up [2] online.

## Previous-findings resolution

"Resolved" cites the sentence in the current text; "residual" points to this report.

| Earlier finding | Status | Where in the current text |
|---|---|---|
| 12-19 (1st) F1 side conditions at (2,3,8,3) | RESOLVED | `:122-125` ("Here $i=3\ge2$ and $2\le u=3\le p^{i-1}=4$ ... the single value $5$") |
| 12-19 (1st) F8 §4.2 reading; hybrid matrix label | RESOLVED | `:240-245` (printed sentence quoted, "This note reads ..."); matrix split `:615-616` |
| 12-19 (1st) F12 Example 1 paraphrase | RESOLVED | `:553` quotes the printed claim |
| 12-19 (1st) F13 §8 coverage vs "claim-by-claim" | PARTLY: rows added `:545-547`, `:556-559`, scope sentence `:534-541`; residual F1, F2 | this report |
| 12-19 (1st) F15 "recoverable" | RESOLVED | `:552`, `:561-565` |
| 12-19 (1st) F17 SAT artifact unnamed | RESOLVED | `:573-577` |
| 12-19 (1st) F18 matrix hybrid label, cap-row scope, missing rows | RESOLVED, except row `:629` (see F3) | `:614-616`, `:620-621`, `:626-628` |
| 12-19 (1st) F14 Case 3 RESTATE | ADOPTED | `:551` |
| 12-19 (1st) F21 date; F23 "once a coloring exists" | RESOLVED | `:4`; `:53-57` |
| 12-19 (1st) F11, F22 (strengthen) | not adopted; remain S1-S4 | |
| 12-19 (1st) F19 DOI and arXiv number | RESOLVED by this pass's lookups | "Reference check" |
| 12-19 (1st) F16 blueprint `[stale]` flag | outside the note; not re-run | |
| 12-19 (2nd) F1 §8 scope sentence not exhaustive | PARTLY: the sentence no longer says "finds only", names Corollary 7 (`:539-540`), the p. 14 outline (`:537-538`), the p. 9 sentence (`:547`) and Lemma 2(1) (`:545`); residual F1 (wrong section), F2 ("describe") | `:534-541` |
| 12-19 (2nd) F2 "Values correct" in the S₄ row | RESOLVED | `:557` ("Not affected by this error"; "the value for $k=1$ is the source's") |
| 12-19 (2nd) F3 Case 3 inequality at i=1 and the last step | RESOLVED | `:551` ("where the sum has $i-1$ terms (none for $i=1$), each at least $1$"); algebra re-derived |
| 12-19 (2nd) F4(a) no matrix row for §4.1 | RESOLVED | `:614` |
| 12-19 (2nd) F4(b) row "Downstream dependency entries" mixes labels | NOT RESOLVED: row `:629` unchanged; the caveat sentence `:566-569` was added instead and is incomplete | F3 |
| 12-19 (2nd) F5 diagnosis stated as fact at `:35`, `:626-629` | RESOLVED | `:35-36`, `:635` |
| 12-19 (2nd) F14 Lean axioms unchecked | RESOLVED by measurement | "Lean sorry graph" |
| 12-19 (2nd) F16 DOI and arXiv number | RESOLVED by lookups | "Reference check" |
| 12-19 (2nd) S1-S3 | not adopted by the author; remain S1-S4 | |
| 10-11 F5 Lemma 1.1 every N≥m | RESOLVED | `:68-79` |
| 10-11 F7 two directions of (4.1), (4.2) | RESOLVED | `:222-226` |
| 10-11 F9 §7.1 "collect precisely" (pairs, ℓ≥p^i−1) | RESOLVED | `:496-516` |
| 10-11 F11 "recoverable" rows | RESOLVED | `:552`, `:555`, `:561-565` |
| 10-11 F12 Example 1, second invalid step | RESOLVED | `:553` |
| 10-11 F13 Lean declaration unnamed | RESOLVED | `:579-588` |
| 10-11 F14 "Proven" merged Lean and pen-and-paper | RESOLVED | `:602-631` |
| 10-11 F4 (optional) restate "p prime, i ≥ 1" at Claim 4 | RESOLVED | `:32-33` |

## Public README check

Read: `public/dswh25-prime-power-correction/README.md` (208 lines), submodule checkout `67a326a`, the same commit as the project's gitlink. This checkout predates the v1.0.0 preparation: the project commit `61c1e5829` (2026-12-19 20:10:28) changed `scripts/dswh-public/README.template.md`, `CITATION.cff` and `assemble.py`, but no tag or new commit exists in the checkout. I read the checkout as published and compared with the template where the template already differs.

Does the README overstate anything relative to my findings? No. Its label table says "audited, not CERTIFIED" for every claim; Claims 1-4 carry PROVEN (pen-and-paper), Claim 1 and 2 with the source-transcription caveat; the Lean row says core axioms only and was measured; the computations are labelled EMPIRICALLY VERIFIED with scopes; "What is not claimed" is accurate. It is stale, not overstated.

If this report is published and the note is NOT certified (the present verdict), Adam would change:

1. **Pass count and report list**: "three audit reports", "Three audit passes", "the three audits were performed by model agents" (template lines 5, 13, 63, 67, 142) become four; add this report to the Files list and to the "Paths in the audit reports" table; the second 2026-12-19 pass is no longer the last.
2. **Audit status bullet** (template lines 75-77): "The note was edited once more after the second 2026-12-19 report ... and those edits were not re-audited. For that reason the note is not CERTIFIED." Replace by: those edits were audited by the third pass of 2026-12-19, which found no mathematical error and three blocking wording findings in Section 8 (F1-F3); the note is not CERTIFIED for that reason.
3. **Lean row** (label table): "The second pass of that date did not re-measure the axioms (it lists them as unchecked)" is superseded: the third pass re-measured both declarations and got `[propext, Classical.choice, Quot.sound]` (no `sorryAx`), with the limits stated under F15 (no `lake build`; local checkout of the public repository, not the live remote).
4. **"What is not claimed" bullet on [1]'s DOI and arXiv number** (template lines 119-121): superseded by the Crossref and arXiv lookups in "Reference check"; keep the sentence that the arXiv page carries no cross-reference to the EJC article.
5. **"infinite family ... proved for p = 2 only ... an argument ... that no one has audited"**: the third pass re-derived the general-p inequality and checked 22 cases (S2); it may say "re-derived by the third pass but not in the note".
6. **Provenance**: the SHA-256 lines still name `c2563d04…` as the working copy; the working copy is now `2636eeea…` (commit `0ba54b0c4`), pinned by the v1.0.0 template. Add this report's file to the SHA table. If the published note is regenerated after edits for F1-F3, the audited-version pins change again.
7. **Date paragraph**: the checkout still says the note is a draft with "December 2026 — draft"; the template (`61c1e5829`) already replaces it. After a v1.0.0 release the sentence "This repository has no tag, no release and no DOI" (template line 152) is stale.

If the findings F1-F3 are repaired and a scoped re-audit of that diff certifies the new text: every "audited, not CERTIFIED" cell, the Audit status section, the first paragraph and the pinned SHA values change to name the certified text; the note copy, `.tex` and `.pdf` are regenerated from it.

## Required before CERTIFIED

Blocking:

1. **F1**: at `:547` replace "at the end of Section 2 (p. 9)" by "in Section 5, after Lemma 1 (p. 9)".
2. **F2**: make the `:534-541` scope sentence match the table: either add the p. 10 sentence ("We will be able to do so when l is large enough") to the Introduction/Concluding Remarks row, or replace "cite or describe" by "name" and say that unnamed descriptions are not listed.
3. **F3**: extend the parenthesis of the caveat sentence at `:566-569` (add the S₄ value 3 for k≥2 and the proved facts of the Example 1 row), replace "the other entries" by "the remaining parts of the entries", and either add a PROVEN (pen-and-paper) matrix row for them or fold them into rows `:627`/`:628`.

Non-blocking (not to be added to the note): S1 minimality of (2,3,8,3); S2 counterexamples at every prime and i≥3; S3 Lemma 1.1 and Theorem 6.1 without ℓ≥2 (and m≥2); S4 strict non-minimality of the Case 3 threshold for i≥3; S5 classification of safe pairs of valuation ≥1.

No bibliographic identifier remains unchecked, so no item is exempt on that ground. After the three edits the next pass needs to audit only that diff (three localized changes in Section 8, plus the matrix row if added) and confirm that nothing else changed.
