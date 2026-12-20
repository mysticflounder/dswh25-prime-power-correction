# Math Skeptic Audit: DSWH25 prime-power correction note (fourth pass of 2026-12-19, scoped re-audit of one diff)

**Target**: `docs/paper/dswh25-prime-power-correction-note-draft.md`
(SHA-256 `1679b1ad5c525d5816699ce6da259a4955dd5a62b6faf99cdf5a71cb0c53e0c6`,
663 lines, commit `503f9d0a4` (2026-12-19 20:37:04 -0800); the working copy of the
Markdown and of the PDF equals `HEAD`; the digest was the same at the start and at
the end of this audit). Paired PDF
`docs/paper/dswh25-prime-power-correction-note-draft.pdf` (19 pages, SHA-256
`f9178862f10bcd03bc3324778056d98b6120def86b96e51a59dae13bc80bf4ae`, byte-identical
to the PDF committed in `503f9d0a4`).
**Base**: commit `0ba54b0c4`, note SHA-256
`2636eeea77e7c6987f05693c18c70cdc83e631fd71a5a28fd615ec846a063669` (660 lines),
PDF 18 pages, SHA-256 `b72bf3aab90ec2162007745b9e68247546b766efd4017e40d6dbccf9f3816776`.
**Prior report**: `docs/skeptic-dswh25-prime-power-correction-note-2026-12-19-3.md`
(NEEDS WORK; F1-F3 blocking; S1-S5 non-blocking, not to be added).
**Source**: `docs/references/dorville-etal-2025.pdf` (SHA-256
`d76426b767d55d6f567d8a238137f90a70d4ca6f251a4fda084f142457813388`, verified;
`pdftotext -layout`, 19 pages; page numbers are the journal page numbers printed in the PDF).
**Date**: 2026-12-19
**Verdict**: CERTIFIED for the pinned text `1679b1ad…`, with the scope stated below
(this pass audits the diff `0ba54b0c4..503f9d0a4` only; the unchanged lines rest on
the third pass, which found nothing outside F1-F3, plus the byte-identity shown in D1).
**Claims audited**: 10 ledger rows (10 confirmed, 0 downgraded, 0 upgraded, 0 to
restate, 0 to clarify, 0 strengthen candidates); three wording points (R1-R3) are
each ruled OK below, with the grounds, so that the caller can overrule a ruling.

Line numbers are lines of the Markdown target at `HEAD` unless "base" is written;
base line numbers are those the third report used (lines after the caveat sentence
shift by +2 against the base, and matrix rows after the new row by +3).

## Summary

**The three blocking findings of the third pass are resolved, and the diff adds
nothing wrong.** The diff is exactly four edits (D1) and every other line is
byte-identical to the base. F1: the source sentence is in Section 5, right after
Lemma 1, on p. 9, and the row now says so. F2: the p. 10 passage that announces exact
values for 1 ≤ k ≤ pⁱ − 2 "when l is large enough" is on p. 10, is now in the
Introduction/Concluding Remarks row, and my own page-by-page search of the source finds
no other unnamed description of Theorem 8, Lemma 2 or Corollary 8 without a row. F3: the
caveat sentence now sorts every Section 8 row correctly (row-by-row table below), and the
new matrix row `:631` carries one label, PROVEN (pen-and-paper), supported by Corollary
6.2, Section 4.5 and Lemma 1.1. I recomputed the finite facts behind the new row and they
agree (computation record). The PDF text differs from the base PDF only where the diff
says it should. No banned word and no weasel word occurs in the new text, and no label
changed except by the added row.

Three wording points (R1-R3) each have a ruling below, and each ruling is OK. The grounds:
R1, the row's own qualifier "describing Theorem 8 as giving the values" singles out one
statement in the p. 10 paragraph, and "before" does not mean "immediately before"; R2,
the displayed coloring is the lower half of the listed fact S₈(4,8)=7, and each of its
classes is covered by an argument in the note (stated under the matrix row); R3, Corollary
6.2 inside Sections 4 to 6.2 gives S₈(4,8)=7 outright at k = 4 ≥ 3. The caller may
overrule any of the three; none of the rulings changes a label.

Not re-checked (state of the prior pass stands, nothing there changed): the mathematics of
Claims 1-4, Lemma 1.1, Lemma 3.1, Theorems 5.1 and 6.1, Corollary 6.2 and Sections 4, 6,
7 as proofs (I used them as given, and I re-ran only the finite facts named in the
computation record); the two Lean declarations and their axiom lists (Section 9; no
`lake build`, no `#print axioms` run); reference [1] and its DOI and arXiv number; the
public README and the public checkout (not opened); the numerical statements of Theorems
9 and 10 and the values of S₉; Theorem 8's printed proof beyond the branches the rows cite.

## Claim ledger

Labels: PROVEN-P = PROVEN (pen-and-paper); SRC = checked against source (bookkeeping, no
mathematical claim); EV = EMPIRICALLY VERIFIED (scope in the computation record).

| ID | Location | Claim | Stated label | Supported label | Verdict |
|----|----------|-------|--------------|-----------------|---------|
| D1 | diff | The diff is the four intended edits and nothing else | n/a | verified by `git diff -U0 0ba54b0c4 503f9d0a4` (four hunks) | OK |
| D2 | `:547` | Forward reference is in "Section 5, after Lemma 1 (p. 9)" | SRC (matrix `:632`) | SRC, verified on p. 9 | OK (F1 resolved) |
| D3 | `:556` | Introduction (p. 3), "the sentence before Lemma 2 (p. 10)" and Concluding Remarks (p. 18) describe Theorem 8 as giving the values of S_{pⁱ}(k,ℓ); "Overstated as printed" | SRC | SRC, verified on pp. 3, 10, 18 | OK (F2 resolved; ruling R1) |
| D4 | `:534-541`, `:15-17` | Scope sentence ("cite or describe") and the abstract's "claim-by-claim account" now agree with the table | SRC | SRC; no unlisted statement that cites or describes the three items found | OK |
| D5 | `:566-571` | Caveat sentence: the proved facts and the dependency checks | SRC (sorting) | each of 15 rows sorted correctly | OK (F3 resolved; ruling R3) |
| D6 | `:631` | New matrix row: value 3 of S₄(k,ℓ) for k ≥ 2; failure of the printed Example 1 claim at {2,6}; S₈(4,8) ≤ 7 | PROVEN-P | PROVEN-P, plus EV (finite agreement) | OK (ruling R2) |
| D7 | `:557` | Value 3 of S₄(k,ℓ) for k ≥ 2 follows from Corollary 6.2 (p = 2, i = 2, even ℓ) | PROVEN-P (new matrix row) | PROVEN-P | OK |
| D8 | `:553` | Example 1: the printed claim fails at {2,6}; {1,3,5,7} lies in the safe class {1,3,5,7}; Lemma 1.1 gives the upper bound | PROVEN-P (rows `:629`, `:631`) | PROVEN-P | OK |
| D9 | PDF vs Markdown | PDF text differs from the base PDF only as the diff says | n/a | verified | OK |
| D10 | `:631` and the rest | One label per row; no label upgraded without evidence | convention `:604-609` | respected | OK |

## Findings

| Finding | Verdict | Blocks CERTIFIED? |
|---|---|---|
| D1 diff composition | OK | no |
| F1 (third pass) forward-reference location | RESOLVED, OK | no |
| F2 (third pass) p. 10 description and scope sentence | RESOLVED, OK (ruling R1) | no |
| F3 (third pass) caveat sentence and matrix | RESOLVED, OK (rulings R2, R3) | no |
| Matrix row `:631` | OK | no |
| PDF text | OK | no |
| Banned and weasel words in new text | none | no |
| Label convention and drift | OK | no |

### D1: the diff is four edits and nothing else
- **Pass**: negative
- **Location**: `git diff -U0 0ba54b0c4 503f9d0a4 -- docs/paper/dswh25-prime-power-correction-note-draft.md`
- **Quote**: hunk headers `@@ -547 +547 @@`, `@@ -556 +556 @@`, `@@ -568,2 +568,4 @@`, `@@ -628,0 +631 @@`; `--numstat` gives `7 4`; `git diff --check` reports no whitespace error.
- **Stated label**: n/a
- **Evidence present**: The four hunks are (1) `:547` the forward-reference row, "at the end of Section 2" to "in Section 5, after Lemma 1"; (2) `:556` the Introduction row gains "the sentence before Lemma 2 (p. 10)"; (3) `:566-571` the caveat sentence; (4) one inserted matrix row `:631`. The word-level diff lists exactly these replacements and nothing else. The file grows from 660 to 663 lines (+2 in the caveat, +1 for the row). `git log 0ba54b0c4..503f9d0a4 -- docs/paper/` shows only `503f9d0a4`. The working-copy Markdown and PDF equal `HEAD` (`git diff --quiet HEAD -- <both>`).
- **Actual label**: n/a
- **Verdict**: OK
- **Reason**: All other 656 base lines are unchanged lines of the new file (the unified diff with zero context shows no other hunk).
- **Path forward**: none.

### F1 (third pass): the forward-reference row names Section 5
- **Pass**: negative
- **Location**: `:547`
- **Quote**: "Forward reference in Section 5, after Lemma 1 (p. 9): the matching upper bound for $k\le p-1$ and the case $k\ge p$ “will be proven in Theorem 8”"
- **Stated label**: SRC (matrix row `:632`; convention `:607-609`: "a statement was compared with the archived journal PDF")
- **Evidence present**: Source p. 9 (`pdftotext -layout -f 9 -l 9`): after the end of Section 4 (the proof of Theorem 7), the heading "5. S_m(k, l) when m is a Prime Power" begins on the page; then "Lemma 1. Let p be a prime and a, i, l ∈ Z⁺. If a ≠ 0 ∈ Z/pⁱZ and l ≢ 1 (mod p), then the singleton {a} is a l-sum-free set modulo pⁱ." with its proof; then: "The above lemma gives rise to a nice lower bound for S_{pⁱ}(k, l) when k ≤ p − 1. The matching upper bound and the case where k ≥ p will be proven in Theorem 8." The quoted words "will be proven in Theorem 8" occur verbatim. The paraphrase in the row (the upper bound for k ≤ p − 1; the case k ≥ p) follows the sentence. The page, the section and the position agree. The row's Status and Reason are unchanged and were found right in the third pass (Case 1 for k ≤ p − 1; Case 2 and Case 3 for k ≥ p: Case 2 covers p ≤ k ≤ p + pⁱ⁻¹ − 2 and Case 3 covers k ≥ p + pⁱ⁻¹ − 2).
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The location is now correct.
- **Path forward**: none.

### F2 (third pass): the p. 10 passage is in the Introduction/Concluding Remarks row; the scope sentence matches the table
- **Pass**: negative
- **Location**: `:556`, `:534-541`, `:15-17`
- **Quote**: "Introduction (p. 3), the sentence before Lemma 2 (p. 10) and Concluding Remarks (p. 18), describing Theorem 8 as giving the values of $S_{p^i}(k,\ell)$ | Overstated as printed | They describe Theorem 8 as a whole, and its middle branch is false."
- **Stated label**: SRC
- **Evidence present**:
  - p. 3: "Our most general result (Theorem 8) gives the explicit values of S_{pⁱ}(k, l) where p is prime and l ≥ pⁱ − 1." p. 18: "Our most comprehensive result is Theorem 8, which gives, for big enough l, the exact values of S_{pⁱ}(k, l)." Both name Theorem 8.
  - p. 10, immediately before Lemma 2 and after Corollary 7: "Since the case for k ≥ pⁱ − 1 is covered by Corollary 7, it would be ideal to find exact values for S_{pⁱ}(k, l) for 1 ≤ k ≤ pⁱ − 2. We will be able to do so when l is large enough. First, we need the following lemmas." The passage is on p. 10. It announces exact values over the whole range 1 ≤ k ≤ pⁱ − 2 for large ℓ. Theorem 8 (p. 11) is the result that delivers that announcement: p. 3 and p. 18 describe it in the same terms ("explicit values", "for big enough l, the exact values"), and the lemmas that follow are the ones Theorem 8's proof cites. The status "Overstated as printed" fits: the announced range includes the middle branch, which is false. "They describe Theorem 8 as a whole" is accurate for all three places.
  - My own page-by-page search of the source. I read the text of every page, pp. 1-19 (`pdftotext -layout`, one file per page), without relying on the earlier report's list, and also ran whitespace-normalized patterns over all 19 pages ("Theorem 8", "Lemma 2", "Corollary 8", "Corollaries 2, 5, 8", "prime power", "most general", "general result", "large enough", "exact value", "explicit value", "Spi", "valuation", "p-adic"). The named hits are on pp. 3, 9, 10, 11, 12, 13, 14, 15, 18. Pages with no hit and no description of the three items: pp. 1-2 apart from the abstract sentence below, pp. 4-8 (the physics remark, Theorems 3 and 4, Corollaries 1-5, Theorem 5, the proofs of Theorems 6 and 7, which cite Corollaries 2-5 and Theorems 4 and 5 only), pp. 16-17 (the proof of Theorem 10, which cites Corollaries 5, 6, Lemma 1 and Theorem 5), p. 19 (references). Each is covered by a row or by a sentence of the scope paragraph: p. 3 (Introduction row), p. 9 (forward-reference row), p. 10 (Lemma 2(1), Lemma 2(2) rows; the passage above), p. 11 (Theorem 8 rows; Case 1 cites part 1, Case 2 cites part 2), p. 12 (Case 3 row; S₄ row; Corollary 8 row; S₈/S₉ row; Example 1 row), p. 13 (Example 1 row; Theorem 9's "By Corollary 8", Theorems 9 and 10 row), p. 14 (the outline of the proof of Theorem 10 that lists "Corollaries 2, 5, 8, and Theorem 5": scope sentence `:537-538`), p. 15 (Theorem 10's "By Corollary 8"), p. 18 (Introduction/Concluding row; S₈/S₉ row; Problem 1 row). Statements that state what Theorem 8 gives without naming it: only the p. 10 passage. Statements I examined and ruled out as not describing Theorem 8's content: the abstract on p. 1 ("we obtain new general results for S_m(k, l) and S_{pⁱ}(k, l) ... Using these results, we determine the exact values of S_m(k, l) for m = 4, 5, 6, 7") and p. 3 ("In this paper, we obtain new exact values for S_m(k, l)"): they do not say what Theorem 8 gives, and they stay true after the correction (Lemma 1, Corollaries 6 and 7 and Cases 1 and 3 are general results on S_{pⁱ}); p. 13 ("we apply the above general results to determine the values of S₅(k, l) and S₇(k, l)") and p. 14 ("some of the general results we have proven thus far"): they concern use, and the Theorems 9 and 10 row records the dependency on Corollary 8; p. 18 ("we completely established the values of S_m(k, l) when m = 4, 5, 6, and 7 in Theorems 6, 7, 9, and 10"): names theorems that have rows.
  - Scope sentence `:535-541`: "The table lists the statements of the 2025 paper that cite or describe Theorem 8, Lemma 2 or Corollary 8, found by reading the source and by a text search for those names". With the p. 10 passage listed, the table lists every statement the search found that names or describes the three items, so the sentence is a true statement of the table's scope. The abstract's "claim-by-claim account of which parts of the 2025 paper are affected and which are not" is read within that scope sentence at the head of Section 8, as the third report ruled.
- **Actual label**: SRC
- **Verdict**: OK
- **Reason**: The p. 10 passage has a row, the row's Status and Reason are accurate for it, and no other statement that cites or describes the three items lacks a row.
- **Ruling R1 (OK)**: "the sentence before Lemma 2 (p. 10)". "Before" does not say "immediately before", and the row's own qualifier ("describing Theorem 8 as giving the values of S_{pⁱ}(k,ℓ)") picks out a single sentence in the p. 10 paragraph that precedes Lemma 2: "We will be able to do so when l is large enough." The other two sentences of the paragraph state a wish ("it would be ideal to find exact values") and announce the lemmas ("First, we need the following lemmas."), so neither describes what Theorem 8 gives as delivered. The pointer is accurate, the page is right, and the quotation that follows the pointer in the row's content is not altered. This is a ruling on a pointer; the caller may overrule it, in which case the one-phrase reading "the passage before Lemma 2" would remove any doubt.
- **Path forward**: none.

### F3 (third pass): the caveat sentence sorts every Section 8 row correctly
- **Pass**: negative, then positive
- **Location**: `:566-571`, `:631-632`
- **Quote**: "Entries that assert a proved fact (Lemma 2(2) is false, the middle branch is false, the numerical conclusion of Case 3, the value of $S_8(3,\ell)$, the value $3$ of $S_4(k,\ell)$ for $k\ge2$, and the facts about $\lbrace 2,6\rbrace $, $\lbrace 1,3,5,7\rbrace $ and $S_8(4,8)=7$ in the Example 1 row) rest on Sections 4 to 6.2; the remaining parts of the entries are dependency checks against the source text."
- **Stated label**: sorts each Section 8 entry into "proved fact" or "dependency check against the source text"
- **Evidence present**: I sorted every row of the table (`:545-559`) by its assertions. P = proved in the note (list item named); D = dependency or source comparison (checked against the PDF in the third pass and spot-checked now).

| Row (`:`) | Assertions | Sorting |
|---|---|---|
| Lemma 2(1) (545) | its written proof uses congruence (2), gcd(b−a,pⁱ)=1, t ≤ pⁱ−1 ≤ ℓ, not part 2 | D (p. 10-11) |
| Lemma 2(2) (546) | false; {2,6} at (2,3,8) satisfies the hypotheses and is safe | P: "Lemma 2(2) is false" (4.4, 4.5) |
| forward reference (547) | location and quotation; Case 1 not affected; the case k ≥ p splits into Case 2 and Case 3 | D, with P for "Case 2 false" and "Case 3 valid" (listed) |
| Case 2 (548) | its upper-bound argument invokes Lemma 2(2); S₈(3,8) contradicts its value | D (p. 11) and P: "the middle branch is false" |
| piecewise (549) | one branch of a piecewise equality is false | P (consequence of the middle branch) |
| Case 1 (550) | proof uses Lemma 2(1), not 2(2) | D (p. 11) |
| Case 3 (551) | construction reaches pⁱ−1; cap gives the upper bound; also follows from Corollary 6.2 via p+pⁱ⁻¹−2 ≥ i(p−1); no minimality claimed | D for the construction (p. 12); P: "the numerical conclusion of Case 3" (matrix `:630`) |
| Corollary 8 (552) | specializes to i=1; derivable from Cases 1 and 3; citation should be repaired | D (p. 12) |
| Example 1 (553) | value 7 remains; the displayed lower coloring is valid; Lemma 1.1 gives the upper bound | P: "S₈(4,8)=7" (lower half: the displayed coloring, whose classes are covered as stated under ruling R2; upper half: Lemma 1.1) |
| Example 1 (553), continued | the printed claim on {2,4,6,8} uses Lemma 2(2) and fails at {2,6}; the singleton inference does not follow; 1,3,5,7 lie in the safe class {1,3,5,7} | D for what the source prints and what part 1 of Lemma 2 says (p. 13); P: "the facts about {2,6}" and "{1,3,5,7}" |
| Theorems 6, 7 (554) | no dependency in the written proofs | D |
| Theorems 9, 10 (555) | invoke Corollary 8; numerics not re-derived | D |
| Introduction etc. (556) | describe Theorem 8 as a whole; middle branch false | D, with P: "the middle branch is false" |
| S₄ remark (557) | values come from Case 1 (k=1) and Case 3 (k ≥ 2); value 3 for k ≥ 2 also follows from Corollary 6.2; value for k=1 is the source's | D (p. 12; at p = 2, i = 2 Theorem 8's first branch is 1 ≤ k ≤ 1 and its third branch is k ≥ 2), P: "the value 3 of S₄(k,ℓ) for k ≥ 2"; the k=1 value is an attribution (the source also gets S₄(1,ℓ) = 1 from its Theorem 5 on p. 7, independently of Theorem 8) |
| S₈/S₉ remark (558) | printed middle branch gives 5 for even ℓ ≥ 8; Section 6.2 with i=3 gives 7; other values not re-derived | D for the printed value, P: "the value of S₈(3,ℓ)" |
| Problem 1 (559) | unaffected | D (reading of p. 18) |

  No assertion of proved content is left outside the list, and no source comparison is in the list. The sentence's pointer "Sections 4 to 6.2" names where the carrying results live: Sections 4.4 and 4.5 for {2,6}, Theorem 5.1 for {1,3,5,7} and S₈(3,·), Corollary 6.2 and Section 6.2 for S₄, S₈(3,ℓ), Case 3 and S₈(4,8). The caveat before it (`:561-566`, "None of these entries is a new independent verification of every line of that item") is unchanged and still limits "not affected" and "remains valid".
- **Actual label**: as stated
- **Verdict**: OK
- **Reason**: The under-labelling of the third report's F3 is removed. The remaining-parts clause fixes the earlier reading in which the proved parts of the S₄ and Example 1 rows fell under "the other entries".
- **Ruling R3 (OK)**: "rest on Sections 4 to 6.2" is unchanged wording. The Example 1 row cites Lemma 1.1 (Section 1) for S₈(4,8) ≤ 7, but Corollary 6.2, which lies inside Sections 4 to 6.2, gives S₈(4,8) = 7 outright at p = 2, i = 3, even ℓ = 8, k = 4 ≥ i(p−1) = 3. The facts in the proved list therefore have their statements and proofs inside the range named; Lemma 1.1 enters as an internal step of Theorem 5.1 and Corollary 6.2, as it does for the items the third pass had already accepted under the same wording. The caller may overrule this ruling.
- **Path forward**: none.

### Matrix row `:631`
- **Pass**: negative (evidence), positive (statement)
- **Location**: `:631`; also `:629`, `:632`
- **Quote**: "| Section 8: the value $3$ of $S_4(k,\ell)$ for $k\ge2$; the failure of the printed Example 1 claim at $\lbrace 2,6\rbrace $; the bound $S_8(4,8)\le7$ | PROVEN (pen-and-paper) | done | Section 8, $S_4$ and Example 1 rows, with Corollary 6.2, Section 4.5 and Lemma 1.1 | No |"
- **Stated label**: PROVEN (pen-and-paper), convention `:604-609`: "a complete argument in this note with no gap"
- **Evidence present**:
  - Value 3 of S₄(k,ℓ), k ≥ 2: Corollary 6.2 with p = 2, i = 2 (so i(p−1) = 2 and the hypothesis p ∤ ℓ−1 means ℓ even): S₄(k,ℓ) = 4−1 = 3 for every k ≥ 2 and every even ℓ ≥ 2, so in particular for the row's range, even ℓ ≥ 3. Theorem 6.1 and Corollary 6.2 are in the note (`:406-451`).
  - Failure of the printed Example 1 claim at {2,6}: the printed claim is "no two numbers from {2, 4, 6, 8} can belong to the same 8-sum-free set modulo 8" (source p. 13). Section 4.5 proves that {2,6} is 8-sum-free modulo 8, all repetitions included, so 2 and 6 belong to the same such set. That is a counterexample to the printed claim.
  - S₈(4,8) ≤ 7: Lemma 1.1 with m = 8 (k = 4, ℓ = 8 ≥ 2).
  - Each cited place carries the claim it is cited for: Corollary 6.2 ↔ S₄, Section 4.5 ↔ {2,6}, Lemma 1.1 ↔ the bound. The row has one label, and its claims about the printed text (what the source prints) are source comparisons that the row `:632` covers; the same pattern as the accepted row `:629`.
  - The lower half S₈(4,8) ≥ 7 (named in the caveat as part of "S₈(4,8)=7") is the k = 4 instance of Corollary 6.2 (row `:626`) and also follows from the three-coloring of Theorem 5.1 (`:624`) under the definition of Section 1 ("at most k sets", empty classes allowed).
- **Actual label**: PROVEN (pen-and-paper), as stated
- **Verdict**: OK
- **Reason**: Evidence cited supports each claim; no claim in the row is stronger than its evidence.
- **Ruling R2 (OK)**: two points. (a) The row names "S₈(4,8) ≤ 7" while the caveat sentence names "S₈(4,8)=7" as proved. No label is missing: the equality is the k = 4 instance of Corollary 6.2 (row `:626`) and the three-coloring of Theorem 5.1 (row `:624`) already covers the lower half, and the new row records the half that the Example 1 row justifies by Lemma 1.1. (b) The Example 1 row's "The displayed lower coloring is valid" has no sorting line of its own in the caveat sentence; its place is the lower half of the listed fact "S₈(4,8)=7", which the row itself justifies by that coloring ("The displayed lower coloring is valid, and Lemma 1.1 gives the upper bound"). The source's coloring is {{1,3,5,7},{2},{4},{6}} (p. 13). The note supports each class: {1,3,5,7} and {4} are classes of Theorem 5.1, and each of {2} and {6} is a one-element set {a} with a ≢ 0 (mod 8), whose only 8-term sum is 8a ≡ 0 ≢ a (mod 8), by the same one-term argument that Theorem 5.1 gives for {4} (each is also a subset of the safe set {2,6} of Section 4.5). My computation agrees (all four classes are 8-sum-free modulo 8). No PROVEN label in the matrix rests on this coloring, since Corollary 6.2 and Lemma 1.1 give S₈(4,8) = 7 without it. The caller may overrule this ruling; the way to remove any doubt would be to name the coloring's validity in the proved list.
- **Path forward**: none.

### PDF text
- **Pass**: negative
- **Location**: `docs/paper/dswh25-prime-power-correction-note-draft.pdf`, pp. 12, 13-14, 17-18
- **Evidence present**: `pdftotext` of the base PDF (18 pages) and of the head PDF (19 pages), words compared as a multiset after dropping bare page numbers, and as a sequence. Words only in the base: "other", "end", "3)", "ℓ))" (the replaced "the other entries", "at the end of Section 2", the punctuation of "(p. 3)" and "S₈(3,ℓ))"). Words only in the head: the added text of the four hunks and nothing else. The sequence diff shows the five prose replacements and two artefacts of table reading order around the page break in the matrix; the layout extraction of pp. 17-18 reads the matrix correctly, including the new row and the header repeated on p. 18. Pages 14 and 18 rendered and viewed, and p. 12 read in layout text: the changed passages show "Forward reference in Section 5, after Lemma 1 (p. 9)", "Introduction (p. 3), the sentence before Lemma 2 (p. 10) and Concluding Remarks (p. 18)", the caveat sentence with "the remaining parts of the entries are dependency checks against the source text", and the new row, with its single label "PROVEN (pen-and-paper)". The extra page comes from the added text; the date line and title are unchanged.
- **Verdict**: OK

## Weasel words

Searched the added lines, then the whole note, for the banned prose words (the noun and adjective for interderivability, the phrase for identity of statements, the two-way-implication abbreviation) and for: clearly, obviously, trivially, "it follows", "one can show", should, likely, presumably, similarly, WLOG, "without loss", certainly, easily, simply, essentially, evidently, immediately, appears, seems, "we believe".

- Added lines: no hit.
- Whole note: the same four hits as in the third pass, all in unchanged lines: `:38` "appears below" (location), `:248` "can certainly be divisible by" (supported by §4.4), `:534` and `:552` "should be applied", "should be repaired", "should instead cite" (advice about repairing the source, not a proof step). Banned prose words: none.

## Scope conflation

None found. The new row and the caveat sentence keep three kinds of content apart: proved in the note (listed), compared with the source (remaining parts), and attributed to the source ("the value for k=1 is the source's"). No Lean claim is added or touched.

## Lean sorry graph

Not re-checked. The diff touches no Lean claim; the third pass measured `[propext, Classical.choice, Quot.sound]` for both declarations in Section 9, and Section 9 is byte-identical to the base.

## Underclaims

None blocking. The new row states "≤ 7" where the equality is proved; the equality is stated in the Example 1 row and the caveat sentence, and it is the k = 4 instance of row `:626` (R2). The p. 10 row and the caveat list carry no hedge.

## Strengthen candidates

None new. The S₄ row quotes the source's range "for even ℓ ≥ 3", while Corollary 6.2 gives 3 for k ≥ 2 at every even ℓ ≥ 2; that stronger range is already stated in the note at Section 6.1 (`:471-475`, "S_{2^i}(k,ℓ)=2^i−1 for every even ℓ and every k ≥ i"), and the Section 8 row is a deliberate specialization to the source's remark, so it is not an underclaim. S1-S5 of the third report are unchanged by this diff, not re-evaluated, and not to be added.

## Label drift

Base commit supplied: `0ba54b0c4`. The only label-bearing change is the added matrix row `:631`, new PROVEN (pen-and-paper), whose evidence (Corollary 6.2, Section 4.5, Lemma 1.1) already stood in the base text and is verified above. No existing label changed: every other matrix row is unchanged (the unified diff has no hunk in the matrix other than the insertion), and the label of row `:632` ("Checked against source") still matches what the caveat sentence says about the remaining parts of Section 8. The Status words in rows `:547` and `:556` are unchanged ("Follows the status of the cases of Theorem 8"; "Overstated as printed"). No stronger label without evidence; no weaker label whose evidence supports a stronger one.

## Resolution of the third report's blocking findings

| Finding | Third-pass requirement | Where it is met at `HEAD` | Status |
|---|---|---|---|
| F1 | replace "at the end of Section 2 (p. 9)" by "in Section 5, after Lemma 1 (p. 9)" | `:547`: "Forward reference in Section 5, after Lemma 1 (p. 9)"; source p. 9 verified | RESOLVED |
| F2 | list the p. 10 passage in the Introduction/Concluding row (option a), or reword the scope sentence | `:556`: "Introduction (p. 3), the sentence before Lemma 2 (p. 10) and Concluding Remarks (p. 18)"; p. 10 verified; search of pp. 1-19 finds no other unnamed description (ruling R1) | RESOLVED |
| F3 | extend the proved list with the S₄ value 3 and the Example 1 facts; "the other entries" becomes "the remaining parts of the entries"; add or fold a PROVEN matrix row | `:566-571` and `:631`; all 15 Section 8 rows sorted (table under F3); the row's evidence supports each claim (rulings R2, R3) | RESOLVED |

## Computation record

My own code (standard library only), run as `uv run --no-project python -I <script>` from a scratch directory that was deleted at the end. None of it proves a general statement; every item is EV on its stated scope. The ℓ-fold sumset residues are computed by iterating the Minkowski sum modulo m, and a set is ℓ-sum-free when no member's residue is in it; the partition search is exhaustive backtracking over at most k classes (a new class opens only after the earlier ones), run for every N from 0 to m+3 without assuming monotonicity.

- S₄(k,ℓ), k = 1..4, even ℓ = 2, 4, ..., 14: (1, 3, 3, 3) for every ℓ; the valid-N sets are initial segments. For comparison only: ℓ = 3: (1, 1, 1); ℓ = 5: (0, 0, 0); ℓ = 7: (1, 1, 1) (outside the row's range).
- {2,6} is 8-sum-free modulo 8; among the pairs of {2,4,6,8} the only 8-sum-free pair is {2,6}.
- The source's displayed coloring {{1,3,5,7},{2},{4},{6}} has all four classes 8-sum-free modulo 8; the classes {1,3,5,7}, {2,6}, {4} of Theorem 5.1 are 8-sum-free modulo 8.
- S₈(3,8) = 7 and S₈(4,8) = 7; no partition of [1,N] into at most 4 classes exists for N = 8..11 (ℓ = 8, m = 8).
- S₈(3,ℓ) = 7 for even ℓ = 8, 10, ..., 18 (against the printed value 5).

Other work: `pdftotext -layout` of source pp. 1-19 (all read) and of both PDFs; word-multiset and sequence comparison of the PDF text; `git diff -U0`, `--numstat`, `--check`, `--word-diff`; `cmp` of the committed and working PDF; `sha256sum` of the note, the source PDF and both PDFs (note and PDF re-hashed at the end; see the next paragraph).

**Not checked**: see the end of the Summary. Additionally: whether `docs/paper/` or the public checkout carry a copy of the note that must be regenerated after certification (not opened); `lake build`; any web source.

**Process notes**: all computation ran through `uv run --no-project python -I`. No existing file was edited; the only repository file created is this report. At the end of the audit the note, its PDF and the source PDF re-hashed to the digests given at the top, and `git diff --quiet HEAD` on the note and its PDF passed. The scratch directory was deleted and its absence confirmed. The report is untracked and unstaged; nothing else in the repository was staged or changed by this pass. No network use.

## Required before CERTIFIED

Blocking: none. The text with SHA-256 `1679b1ad5c525d5816699ce6da259a4955dd5a62b6faf99cdf5a71cb0c53e0c6` is CERTIFIED within the scope stated at the top: the diff against `0ba54b0c4` is audited here; the unchanged lines carry the third pass's verdict (no finding outside F1-F3). Any further edit to the note creates a new text that needs its own scoped re-audit.

Rulings the caller may overrule (each is OK as ruled above; if the caller reads any of them as CLARIFY, the verdict becomes NEEDS WORK for that item alone and the repair is the one phrase named in the ruling): R1 the pointer "the sentence before Lemma 2 (p. 10)" at `:556`; R2 the sorting of "The displayed lower coloring is valid" under the listed fact S₈(4,8)=7 at `:566-571`; R3 the range "Sections 4 to 6.2" at `:570`. Not to be added to the note: S1-S5 of the third report.
