# Math Skeptic Audit: DSWH25 prime-power correction note

**Target**: `docs/paper/dswh25-prime-power-correction-note-draft.md`
(SHA-256 `f6eb200e5e6b686cd6d6f2aa0b0ce9f5ea11d0a587feb53f3a01145c775811c7`,
unchanged from the start to the end of this audit), with the paired
`docs/paper/dswh25-prime-power-correction-note-draft.pdf`
(SHA-256 `abba79bbfe542acd7c61b7d2322ff7f014f0711ae81f499ece3232800d8e5a2c`)
**Date**: 2026-12-19
**Verdict**: NEEDS WORK
**Claims audited**: 28 (15 confirmed, 0 downgraded, 0 upgraded, 1 to restate, 9 to clarify, 2 strengthen candidates, 1 unchecked)

Line numbers below are lines of the Markdown target. Page numbers for the
source are the journal page numbers printed in
`docs/references/dorville-etal-2025.pdf` (SHA-256 `d76426b7…13388`, matches
the digest in the note at `:566-569`).

## Summary

The four headline claims hold and are correctly labelled. I found no
mathematical error and no mislabeled headline claim. I re-derived every proof
step by hand, checked every quotation of the source against the archived PDF,
re-measured the Lean axioms, and ran independent exhaustive computations that
agree with claims 1–4 (see "Computation record").

The verdict is NEEDS WORK because the audit's presumption is not rebutted on a
set of secondary items, none of which touches claims 1–4:

- The completion matrix gives one load-bearing row a hybrid label that is not
  in the note's own three-label convention (`:589`, F8), and its cap rows are
  worded narrower than their evidence (`:593-594`, F18). The row should be
  split into a source check and a pen-and-paper proof.
- The abstract promises a "claim-by-claim account" (`:16`), but Section 8 omits
  statements of the 2025 paper that the error does affect or that cite
  Theorem 8 (F13).
- The Example 1 row paraphrases the source's pairwise-separation sentence as
  "must be singletons" (`:535`, F12).
- The SAT-coloring sentence names no artifact (`:550-551`, F17).
- The Corollary 8 row says "recoverable" (`:534`), a word the limited-meaning
  caveat at `:540-545` does not cover (F15).
- §2 does not state the side conditions that make the middle branch apply at
  the tuple (2,3,8,3) (`:104-119`, F1).

Every non-OK item concerns a label, an attribution or the coverage of a
table. None is a mathematical error.

**Blocking status.** The task's rule is that CERTIFIED needs every finding OK;
the skill's rule is that an unstated stronger result and a STRENGTHEN CANDIDATE
are reported but do not block. Applying both:

| Finding | Verdict | Blocks CERTIFIED? |
|---|---|---|
| F1 side conditions at the tuple (2,3,8,3) | CLARIFY | Yes (task rule; minor) |
| F8 source-reading paraphrase and hybrid matrix label | CLARIFY | Yes |
| F12 Example 1 paraphrase of the printed step 1 | CLARIFY | Yes |
| F13 §8 coverage against the abstract's "claim-by-claim account" | CLARIFY | Yes |
| F15 "recoverable" outside the caveat | CLARIFY | Yes (minor) |
| F17 SAT coloring names no artifact | CLARIFY | Yes (minor) |
| F18 matrix: hybrid label, scope wording of the cap rows, missing rows | CLARIFY | Yes |
| F14 Case 3 row, Cor 6.2 re-derives it | RESTATE (unstated stronger result) | No (skill rule) |
| F11 provable minimality of the S_8(3,8) counterexample | STRENGTHEN CANDIDATE | No (skill rule); the hedge keeps the sentence accurate |
| F22 unused hypotheses; odd-prime instances | STRENGTHEN CANDIDATE | No |
| F19 DOI/arXiv of [1] | UNCHECKED | No: no edit to the note clears it; listed under "Not checked" |
| F21 date field; F23 "once a coloring exists" | CLARIFY (metadata, wording) | No (the skill says not to chase typography or wording that carries no label) |

What stands (all re-verified): Lemma 1.1, Lemma 3.1, the new two-direction
paragraph after (4.2) (`:215-220`), the reconstruction of Lemma 2(2) and its
failure, §4.4–4.5, Theorem 5.1, Theorem 6.1, Corollary 6.2, §6.2, §7.1, the
source quotations in §2 and §8, the Lean claim at `:554-560` (both declarations
depend only on `propext`, `Classical.choice`, `Quot.sound`; the file is
byte-identical in the public repository), and the PDF/Markdown agreement.

Largest overclaim risk: the matrix row at `:589` (hybrid label) and the
unqualified-looking "smallest" at `:8`. Largest underclaim: Corollary 6.2
re-derives the numerical conclusion of the source's Case 3 (so the Section 8
row at `:533` can be upgraded from "source-dependent" to proved), and the
counterexample family is not confined to p = 2 (F14, F22).

Earlier report (`docs/skeptic-dswh25-prime-power-correction-note-2026-10-11.md`):
I formed my view of the current note first and read that report afterwards. Its
items F5, F7, F9, F12, F13, F14 are fixed in the current text, and I confirmed
each fix independently (its F5 at `:67-75` under my F5; its F7 at `:215-220`
under my F7; its F9 in §7.1 under my F9; its F12 at `:535`, where only the
paraphrase of step 1 remains, my F12; its F13 at `:554-560`, my F16; its F14 in
the matrix convention at `:577-582`, my F18). Its F11 is fixed except for the
word "recoverable" in the Corollary 8 row (my F15). My other new items are F1 (side
conditions), F8, F11, F13, F14, F17, F18(c), F19, F21–F23.

## Claim ledger

Labels: PROVEN-P = PROVEN (pen-and-paper); PROVEN-L = PROVEN (Lean);
EV = EMPIRICALLY VERIFIED; SRC = checked against source (bookkeeping, no
mathematical claim).

| ID | Location | Claim | Stated label | Supported label | Verdict |
|----|----------|-------|--------------|-----------------|---------|
| L1 | `:24-26`, `:80-123` | Printed middle branch gives S_8(3,8)=5 | PROVEN-P (matrix `:587`) | SRC for the transcription, PROVEN-P for the arithmetic; side conditions of the branch not stated | CLARIFY (F1) |
| L2 | `:27-29`, `:260-330` | Lemma 2(2) is false: {2,6} satisfies its hypotheses and is 8-sum-free mod 8 | PROVEN-P | PROVEN-P (+EV) | OK |
| L3 | `:30-31`, `:332-371` | S_8(3,8)=7 | PROVEN-P | PROVEN-P (+EV) | OK |
| L4 | `:32-33`, `:373-441` | S_{p^i}(k,ℓ)=p^i−1 for p∤(ℓ−1), k≥i(p−1) | PROVEN-P | PROVEN-P (+EV on 6495 instances) | OK |
| L5 | `:62-78` | Lemma 1.1: S_m(k,ℓ)≤m−1; "equation (2) of [1], with the same argument" | PROVEN-P | PROVEN-P and PROVEN-L (Lean form) | OK |
| L6 | `:130-167` | Lemma 3.1 and its two consequences | PROVEN-P | PROVEN-P | OK |
| L7 | `:173-220` | §4.1 setup, relabeling, j1<i, (4.2), the two-direction paragraph | PROVEN-P | PROVEN-P | OK |
| L8 | `:234-255` | §4.2 reading of the printed proof and the form of the error | PROVEN-P "from the source text as read" (`:589`) | SRC (reading) + PROVEN-P (form of error) | CLARIFY (F8) |
| L9 | `:257-283`, `:486-506` | §4.3 surviving/failed subcases; §7.1 narrower statement | PROVEN-P | PROVEN-P | OK |
| L10 | `:285-330` | §4.4 hypotheses and (4.3); §4.5 sumset {0,4} | PROVEN-P | PROVEN-P (+EV) | OK |
| L11 | `:467-482` | §6.2 infinite family (p=2, i≥3) | PROVEN-P | PROVEN-P, conditional on the printed reading (L1) | OK |
| L12 | `:82-119` | (2.1) transcribes Theorem 8 | SRC | SRC, verified against PDF p.11 | OK |
| L13 | `:527-538` rows Lemma 2(2), Case 2, piecewise, Case 1, Thm 6/7 | Dependency statements | none (SRC + limited-meaning caveat `:540-545`) | SRC, verified | OK |
| L14 | `:533` | Case 3 numerical conclusion remains valid | SRC with caveat | PROVEN-P is available from Cor 6.2 | RESTATE (F14) |
| L15 | `:534`, `:537` | Corollary 8 recoverable; Theorems 9, 10 repairable | SRC with caveat | SRC; "recoverable" is outside the caveat's word list | CLARIFY (F15) |
| L16 | `:535` | Example 1: value correct, two invalid printed steps | SRC + PROVEN-P | SRC + PROVEN-P; paraphrase of step 1 imprecise | CLARIFY (F12) |
| L17 | `:538`, `:522-526` | "Open Problem 1 unaffected"; "claim-by-claim account" | SRC | incomplete coverage; name differs from source | CLARIFY (F13) |
| L18 | `:554-560` | Lean: two declarations, axioms `propext`, `Classical.choice`, `Quot.sound`, repo `mysticflounder/modular-schur` | PROVEN-L | PROVEN-L (re-measured), file identical in public repo | OK |
| L19 | `:549-552` | "SAT-produced coloring that agrees with (5.1)" | none | SRC (found at `docs/phase2-S8-table.md:90`), uncited | CLARIFY (F17) |
| L20 | `:577-600` | Completion matrix labels and statuses | convention at `:577-582` | rows verified; one hybrid label; no row for §4.3/§7.1/§8 | CLARIFY (F18) |
| L21 | `:623-629` | Reference authors, initials, venue, volume, article number | SRC | SRC, matches both PDFs | OK |
| L22 | `:625` | DOI 10.37236/2374 and arXiv:1306.5635 | SRC | not verifiable from the archived PDF; project record only | UNCHECKED (F19) |
| L23 | `:56-58` | Definition attributed to [1, Section 1.1] | SRC | SRC, matches `chappelon.pdf` §1.1 p.3 | OK |
| L24 | PDF vs Markdown | PDF text agrees with the Markdown | n/a | SRC, verified | OK |
| L25 | `:8-9` | "smallest counterexample produced by the present analysis" | none | a statement about the note's own output; the unhedged minimality is provable but unproved in the note | STRENGTHEN CANDIDATE (F11) |
| L26 | `:54-55` | "interchangeable once a coloring exists" | none | true for empty-allowed convention; qualifier misleading | CLARIFY (F23) |
| L27 | `:4` | "September 2026 — draft" | n/a | stale metadata | CLARIFY (F21) |
| L28 | `:62-78`, `:396-428` | Unused hypotheses; odd-prime counterexamples | n/a | stronger statements available | STRENGTHEN CANDIDATE (F22) |

## Findings

### F1: Claim 1 and the transcription of Theorem 8
- **Pass**: negative
- **Location**: `:24-26`, `:82-119`
- **Quote**: "The printed middle branch of Theorem 8 in D'orville--Sim--Wong--Ho (2025, pp. 11--12) gives $S_8(3,8)=5$."
- **Stated label**: SRC (matrix `:586`) and PROVEN (pen-and-paper) for the arithmetic (`:587`)
- **Evidence present**: `pdftotext` of the archived PDF. Theorem 8 (p.11, proof pp.11–12) reads "Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and the three branches "k, if 1 ≤ k ≤ p − 1 and i ≥ 1", "up − 1, if k = p + (u − 2), i ≥ 2 and 2 ≤ u ≤ p^{i−1}", "p^i − 1, if k ≥ p + (p^{i−1} − 2) and i ≥ 1". The note's (2.1) matches word for word on hypotheses and ranges. With p=2, i=3, ℓ=8, k=3 the middle branch gives u=3, value 5.
- **Actual label**: SRC (transcription) and PROVEN (pen-and-paper) for the arithmetic
- **Verdict**: CLARIFY (minor)
- **Reason**: Transcription, arithmetic and the page citation check. One verification step is left to the reader. §2 (`:104-119`) solves 3=2+(u−2) for u=3 and says "Thus (2.1) asserts S_8(3,8)=5", but never states the side conditions of the middle branch at this tuple (i=3≥2 and 2≤u=3≤p^{i−1}=4), nor that k=3 lies outside the first branch (k≤p−1=1) and the third (k≥p+p^{i−1}−2=4), so that (2.1) assigns it one value. All hold. §6.2 (`:474-478`) does state the corresponding conditions for general i.
- **Path forward**: Add one sentence at `:113-115`: "Here i=3≥2 and 2≤u=3≤4; k=3 is below the first branch's range k≤1 and the third's range k≥4, so (2.1) assigns it the value 5 alone."
- **Path forward**: none.

### F2: Claim 2, Lemma 2(2) is false
- **Pass**: negative
- **Location**: `:27-29`, `:285-330`
- **Quote**: "The pair $a=2$, $b=6$ satisfies all hypotheses of that lemma at $p=2$, $i=3$, and $\ell=8$, but $\lbrace 2,6\rbrace $ is $8$-sum-free modulo $8$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: The source's Lemma 2 (p.10) reads "Let p be a prime and a, b, i, l ∈ Z+. Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and part 2 "If gcd(k1, p) = 1 = gcd(k2, p), a = k1 p^{j1}, b = k2 p^{j2} where j1, j2 ≥ 1, and 1 ≤ a < b ≤ p^i, then a and b do not belong to the same l-sum-free set modulo p^i." All hypotheses hold at (p,i,ℓ,a,b)=(2,3,8,2,6): 2=1·2, 6=3·2, gcd(1,2)=gcd(3,2)=1, j=1≥1, 1≤2<6≤8, 8≥7, 8≢1 (mod 2). §4.5: if exactly r of the eight summands are 6 and the other 8−r are 2, the sum is 16+4r, which is ≡0 (r even) or ≡4 (r odd) mod 8, so the residue set is {0,4}, disjoint from {2,6}. I re-checked this three ways (by hand; all 2^8 tuples; combinations-with-replacement), see "Computation record".
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: The counterexample alone refutes the lemma as printed.
- **Path forward**: none.

### F3: Claim 3, S_8(3,8)=7
- **Pass**: negative
- **Location**: `:332-371`
- **Quote**: "Lemma 1.1 with $m=8$ gives $S_8(3,8)\le7$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: Theorem 5.1. C1={1,3,5,7} (parity: eight odd summands give an even sum, 8 is even, targets are odd), C2={2,6} (§4.5), C3={4} (8·4≡0≠4). Upper bound Lemma 1.1. Full 3^N enumeration for N=1..8 using a multiset-based safety test: partitions exist for N≤7 (e.g. `[[1,3,5,7],[2,6],[4]]` at N=7) and none exists at N=8.
- **Actual label**: PROVEN (pen-and-paper), also EMPIRICALLY VERIFIED on the exhaustive scope above
- **Verdict**: OK
- **Reason**: Complete, and the repetition handling claimed at `:368-371` is accurate.
- **Path forward**: none.

### F4: Claim 4, Theorem 6.1 and Corollary 6.2
- **Pass**: negative
- **Location**: `:32-33`, `:373-441`
- **Quote**: "If $p\nmid(\ell-1)$, every class $C_{j,r}$ in (6.1) is $\ell$-sum-free modulo $p^i$."
- **Stated label**: PROVEN (pen-and-paper), explicitly not Lean (`:560-563`)
- **Evidence present**: Each x_s and y in C_{j,r} is p^j(r+p q) so ≡ p^j r mod p^{j+1}; hence x_1+…+x_ℓ−y ≡ (ℓ−1)p^j r mod p^{j+1}; p∤(ℓ−1)r makes this nonzero mod p^{j+1}; j+1≤i, so a congruence mod p^i would force 0 mod p^{j+1}. Each C_{j,r} is non-empty (it contains r p^j < p^i), the classes partition [1,p^i−1], and there are i(p−1) of them, so Corollary 6.2 follows from Lemma 1.1 with empty colors allowed. No WLOG, no "clearly", repeated summands are handled because each summand is reduced separately. Computation (b): all 6495 instances pass, 688 negative-control instances (p | ℓ−1) all fail.
- **Actual label**: PROVEN (pen-and-paper), also EMPIRICALLY VERIFIED on the scope in "Computation record"
- **Verdict**: OK
- **Reason**: Complete.
- **Path forward**: none.

### F5: Lemma 1.1 and its attribution
- **Pass**: negative
- **Location**: `:62-78`
- **Quote**: "This bound is equation (2) of [1], with the same argument; the proof is repeated here so that the note is self-contained."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: Chappelon et al., §1.1 p.3, displays "Sm(k, l) ⩽ m − 1. (2)" after the argument "since m + . . . + m ≡ m mod m, a l-sum-free set of integers modulo m does not contain the integer m." The note's proof now says "Let N≥m … the color containing m is therefore unsafe … no valid coloring for any N≥m" (the gap the 2026-10-11 report raised, F5 there, is closed). The source of the bound in DSWH25 is its Inequality (1), p.3, "shown in [4]".
- **Actual label**: PROVEN (pen-and-paper), and PROVEN (Lean) for the integer-partition form (F16)
- **Verdict**: OK
- **Reason**: The equation number, the argument and the attribution match.
- **Path forward**: none.

### F6: Lemma 3.1 and its two cases
- **Pass**: negative
- **Location**: `:130-167`
- **Quote**: "has an integer solution precisely when $g$ divides $B$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: Both directions are proved separately (`:137-156`). The edge case A=0 works (g=M, A'=0, M'=1, Bézout 0·r+1·s=1). The consequence "p | A, p | M, p ∤ B gives no solution" follows because g is divisible by p, and if g divided B then p would divide B.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: Complete. "precisely when" is backed by the two directions proved separately, so it does not stand in for an unproved two-way claim.
- **Path forward**: none.

### F7: The new paragraph after (4.2) on the two directions
- **Pass**: negative
- **Location**: `:215-220`
- **Quote**: "Multiplying (4.2) and its modulus by $p^{j_1}$ gives the source congruence (4.1), and dividing (4.1) and its modulus by $p^{j_1}$ gives (4.2), so each of the two congruences implies the other for an integer $t$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: (4.2)⇒(4.1): multiply both sides and the modulus by p^{j1}; b−a=p^{j1}(k2 p^{j2−j1}−k1) and a(1−ℓ)=p^{j1}k1(1−ℓ), modulus p^i=p^{j1}·p^{i−j1}. (4.1)⇒(4.2): both sides and the modulus are divisible by p^{j1}, so dividing preserves the congruence. The directions used are right. §4.2 and §4.4 use (4.1)⇒(4.2) to show the source congruence has no solution (a solution of (4.1) would be a solution of (4.2), resp. (4.3)). §4.3 uses (4.2)⇒(4.1) to build the forbidden sum. This is the sentence the 2026-10-11 report (F7 there) asked for.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: States the two implications and which section uses which. It does not use the banned vocabulary.
- **Path forward**: none.

### F8: §4.2 reading of the printed proof, and the hybrid matrix label
- **Pass**: negative
- **Location**: `:234-235` and `:589`
- **Quote**: "The printed proof considers the possibility $p\mid A$. It observes that a solution would then force $p\mid B$, and says that this case “cannot occur.”" and, in the matrix, "PROVEN (pen-and-paper), from the source text as read and Lemma 3.1".
- **Stated label**: PROVEN (pen-and-paper), qualified by "from the source text as read"
- **Evidence present**: The printed sentence (p.10, proof of Lemma 2 part 2) is: "If gcd(k2 p^{j2−j1} − k1, p) = p, then we must have k1(l − 1) ≡ 0 (mod p). This implies that l ≡ 1 (mod p) for gcd(k1, p) = 1. So, this case cannot occur." The phrase "cannot occur" is exact. The words "a solution would then force" are the note's reconstruction: the printed text does not mention a solution of the congruence, it says "we must have". The reconstruction is the natural reading (the divisibility of k1(l−1) by p follows only from the existence of t), and the counterexample of §4.4–4.5 makes the dismissal wrong under that reading or any other.
- **Actual label**: two different things. (i) What the printed proof says: SRC (bookkeeping). (ii) The inference "p | A, p | M, p ∤ B, hence the congruence has no solution, hence the case cannot occur" is invalid as a way to conclude the lemma: PROVEN (pen-and-paper), by Lemma 3.1 plus §4.4–4.5. The note's own convention (`:577-582`) defines three labels (PROVEN (pen-and-paper), PROVEN (Lean), Checked against source). The matrix row uses a fourth, hybrid label, so the row has not exactly one label.
- **Verdict**: CLARIFY
- **Reason**: The headline claim 2 does not depend on this reading (the counterexample stands alone), which is why this is not a downgrade. But a PROVEN label attached to a statement about what a published proof means overstates what a proof can establish, and the paraphrase inserts a premise ("a solution") the source does not state.
- **Path forward**: Quote the printed sentence verbatim at `:234-235` and mark "a solution would then force" as the note's reconstruction. Split the matrix row into "Checked against source: the printed dismissal of p | A" and "PROVEN (pen-and-paper): that dismissal is invalid, Lemma 3.1 and §4.4–4.5".

### F9: §4.3 and §7.1
- **Pass**: negative
- **Location**: `:257-283`, `:486-506`
- **Quote**: "It fails exactly where two numbers have the same valuation and the same normalized nonzero residue modulo $p$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: j2>j1 gives A≡−k1≢0 (mod p), so A is a unit mod p^{i−j1}; Lemma 3.1 gives t with 0≤t<p^{i−j1}≤p^{i−1}≤p^i−1≤ℓ (uses ℓ≥p^i−1, which §4.3 and §7.1 state). j2=j1 gives A=k2−k1, a unit when k2≢k1 mod p (so t exists) and divisible by p otherwise (no solution, B is a unit). Pairs containing p^i have j2=i>j1, so they fall in the first case. "Fails exactly" is about the displayed mixture (no solution of (4.2)), and §7.1 says so and disclaims classification of all two-element safe sets. Same-valuation, same-residue pairs are exactly the pairs inside one C_{j,r}.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: Hypotheses are stated where used; the earlier scope conflation (earlier report F9) is fixed.
- **Path forward**: none.

### F10: §6.2 infinite family
- **Pass**: negative
- **Location**: `:467-482`
- **Quote**: "For $i\ge3$, $2^i-1>2i-1$. Hence (6.4) and (6.5) disagree for every such $i$ and $\ell$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: p=2, k=i: the middle branch has k=u, so u=i; 2≤i≤2^{i−1} for i≥3 (also holds for i=1,2); i≥2 holds; the third branch needs k≥2^{i−1}>i for i≥3 and the first needs k≤1, so the printed value is 2i−1 only. Corollary 6.2 gives 2^i−1 for even ℓ≥2^i−1 (hypotheses of Theorem 8 hold). 2^i>2i for i≥3. The statement is conditional on the printed reading (L1).
- **Actual label**: PROVEN (pen-and-paper), conditional on the transcription (F1)
- **Verdict**: OK
- **Reason**: Complete. Informational computation: exact S_16(4,ℓ)=15 versus printed 7 for ℓ=16,18,20,22,24.
- **Path forward**: none.

### F11: Abstract: "the smallest counterexample produced by the present analysis"
- **Pass**: negative
- **Location**: `:8-9`
- **Quote**: "At the smallest counterexample produced by the present analysis, the printed formula gives $S_8(3,8)=5$, while the exact value is $S_8(3,8)=7$."
- **Stated label**: implicit PROVEN
- **Evidence present**: none in the note for minimality. The qualifier "produced by the present analysis" makes the sentence true by construction (the smallest among the counterexamples the note produces). Independently: the middle branch exists only for i≥2, so the moduli below 8 are 2, 3, 5, 7 (no middle branch, i=1) and 4 (i=2, only k=2, u=2, printed value 3 = 4−1; this agrees with the exact value for every ℓ satisfying the theorem's hypotheses, because k=2=i(p−1) puts it in the range of the note's own Corollary 6.2). At modulus 8 the smallest admissible ℓ is 8 and the middle branch has k∈{2,3,4}; k=2 gives printed 3 (exact 3), k=3 gives printed 5 (exact 7), k=4 gives 7 (exact 7). So (p,i,ℓ,k)=(2,3,8,3) is the smallest counterexample by modulus, then ℓ, then k. The modulus-8 values are verified exhaustively for ℓ=8,10,…,20 (computation (a)); the modulus-4 case follows from Corollary 6.2 and was also checked exhaustively for ℓ=4,6,8,10 (computation (c)).
- **Actual label**: As hedged, the sentence is true by construction and carries no proof label of its own. The unhedged statement "(2,3,8,3) is the smallest counterexample" is PROVEN by the argument above, which is my argument and has not been audited by anyone else, so I do not upgrade the note on it.
- **Verdict**: STRENGTHEN CANDIDATE
- **Reason**: The note asserts nothing false or over-labeled here; the hedge "produced by the present analysis" is what keeps the sentence accurate. The note leaves a stronger, provable statement unstated. Under the skill this does not block CERTIFIED; I list the phrase under "Weasel words" as well.
- **Path forward**: Either delete "produced by the present analysis" and add the short minimality argument (moduli with a middle branch start at 4, and modulus 4 has no counterexample), or reword to "a counterexample" and drop "smallest". Whoever adds it should audit the argument. See also F22.

### F12: §8 Example 1 row
- **Pass**: negative
- **Location**: `:535`
- **Quote**: "The claim that all of $2,4,6,8$ must be singletons uses the false Lemma 2(2). The printed inference that every number of $[1,8]$ must then be a singleton does not follow even if Lemma 2(2) is granted: part 1 of Lemma 2 says only that two elements of one class are congruent modulo $p$, so it does not separate $1,3,5,7$, which lie in the safe class $\lbrace 1,3,5,7\rbrace $."
- **Stated label**: SRC plus PROVEN (pen-and-paper)
- **Evidence present**: Example 1 (pp.12–13) reads: "Notice that part 2 of Lemma 2 implies that no two numbers from {2, 4, 6, 8} can belong to the same 8-sum-free set modulo 8. Combining this with part 1 of Lemma 2, we infer that the only way to partition [1, 8] into sets that are 8-sum-free modulo 8 is to put each number in a singleton." The printed first step is pairwise separation of the numbers 2, 4, 6, 8; the singleton conclusion comes only after combining with part 1. The note's first sentence paraphrases step 1 as "all of 2,4,6,8 must be singletons". The second sentence (part 1 of Lemma 2 gives only a congruence mod p, so does not separate 1,3,5,7, and the same example's lower bound uses the safe class {1,3,5,7}) is correct and is a real observation: the printed inference contradicts the example's own coloring. The value S_8(4,8)=7 is correct (coloring {1,3,5,7},{2},{4},{6} is valid; Lemma 1.1 bounds above; also Corollary 6.2 with k=4≥3), and only the pair (2,6) among {2,4,6,8} breaks Lemma 2(2).
- **Actual label**: SRC for the two invalid steps (verified); the paraphrase of step 1 is imprecise
- **Verdict**: CLARIFY
- **Reason**: The note should not attribute to the source a sentence it does not print. The two-invalid-steps finding itself is correct.
- **Path forward**: Replace the first sentence by the printed one ("no two numbers from {2,4,6,8} can belong to the same 8-sum-free set modulo 8") and say that this step fails at the pair (2,6).

### F13: §8 coverage against the abstract's "claim-by-claim account"
- **Pass**: negative
- **Location**: `:16-17`, `:522-538`
- **Quote**: "We finish with a claim-by-claim account of which parts of the 2025 paper are affected and which are not." and "| Open Problem 1 | Unaffected | Correcting a claimed formula does not alter the questions as posed. |"
- **Stated label**: SRC (bookkeeping)
- **Evidence present**: The table has ten rows. The source also contains statements that cite or depend on Theorem 8 and that the table does not mention: the introduction's "Our most general result (Theorem 8) gives the explicit values of S_{p^i}(k, l)" (p.3); the remark after Theorem 8, "we can recover part of Theorem 6 (for even l ≥ 3): S4(k, l) = 1 if k = 1, 3 if k ≥ 2" (p.12; for p=2, i=2 Theorem 8 gives k=1 from the first branch and k≥2 from the third branch, since p+p^{i−1}−2=2, and at k=2 the middle branch (u=2) gives the same value 3; the value is correct); and the Concluding Remarks (p.18), "Our most comprehensive result is Theorem 8" and "Theorem 8 gives some of the values of S8(k, l) and S9(k, l) whenever l is at least 7 or 8". The last is affected: among S_8(k,ℓ) with ℓ≥7 even, only k=3 is wrong (computation: ℓ=8,10,…,20, k=1..7, one mismatch, at k=3). Corollaries 6 and 7 and Lemma 1 (the singleton lemma) are also not listed. The source's heading is "Problem 1." (p.18), not "Open Problem 1".
- **Actual label**: SRC with incomplete coverage
- **Verdict**: CLARIFY
- **Reason**: The disclaimers at `:540-545` limit the meaning of the entries but not their completeness, and the abstract promises claim-by-claim coverage. None of the omissions changes a headline claim.
- **Path forward**: Either add rows for the omitted statements (the S_8, S_9 remark and the Theorem 6 remark are the substantive ones), or change the abstract and §8 intro to "an account of the items examined, by proof dependency". Rename the last row "Problem 1".

### F14: §8 Case 3 row, a stronger result the note does not state
- **Pass**: positive
- **Location**: `:533`
- **Quote**: "| Theorem 8, final branch (Case 3) | Numerical conclusion remains valid | Its construction reaches $p^i-1$, and the universal modulus cap supplies the matching upper bound. This does not assert that its stated color threshold is minimal. |"
- **Stated label**: SRC (with the limited-meaning caveat at `:540-545`)
- **Evidence present**: Source Case 3 (p.12): the classes S*_j={x∈[1,p^i−1]: x≡j mod p}, 1≤j≤p−1, plus singletons {d} for p|d. I checked these are valid (residue argument; singleton by the source's Lemma 1). Independently, Corollary 6.2 (this note) gives S_{p^i}(k,ℓ)=p^i−1 for every k≥i(p−1) when p∤(ℓ−1), and p+p^{i−1}−2 ≥ i(p−1) because p^{i−1}−1 = (p−1)(1+p+…+p^{i−2}) and 1+p+…+p^{i−2} ≥ i−1. So the numerical conclusion of Case 3 follows from the note's own Corollary 6.2, with no use of the source's construction and without the source's hypothesis ℓ≥p^i−1. The inequality is an equality for i=1,2 and strict for i≥3 (p=2: i versus 2^{i−1}), so the source's threshold is not minimal for i≥3.
- **Actual label**: The row is labeled as a source-dependent statement; the evidence supports PROVEN (pen-and-paper) for the numerical conclusion.
- **Verdict**: RESTATE
- **Reason**: The note has a proof that makes the row's "remains valid" independent of the source. It states neither the inequality nor the consequence that the threshold is not minimal for i≥3.
- **Path forward**: Add the one-line comparison to the Reason cell, or to §7: "Case 3's conclusion also follows from Corollary 6.2, because p+p^{i−1}−2 ≥ i(p−1)". Add a matrix row for it if it is claimed.

### F15: §8 rows for Lemma 2(2), Case 2, piecewise theorem, Case 1, Corollary 8, Theorems 6/7, Theorems 9/10
- **Pass**: negative
- **Location**: `:529-532`, `:534`, `:536-537`
- **Quote**: "| Theorem 8, first branch (Case 1) | Not affected by this error | The written proof uses Lemma 2(1), not Lemma 2(2). |"
- **Stated label**: SRC with the limited-meaning caveat at `:540-545`
- **Evidence present** (all from the archived PDF): Case 1 (p.11) cites "Corollary 6" and "part 1 of Lemma 2" only. Case 2 (p.11): "By part 2 of Lemma 2, any pair in {p, 2p, . . . , up} cannot be in the same l-sum-free set modulo p^i", used for the upper bound. Corollary 8 (p.12): "By taking i = 1 in Theorem 8". Theorem 9's proof (p.13): "By Corollary 8, for l ≥ 4, …"; Theorem 10's proof (p.15): "By Corollary 8, for l ≥ 6, …". Theorems 6 (proof cites Corollary 2, Theorem 5, Corollaries 4, 5) and 7 (cites Corollaries 2, 3, 4, 5, Theorem 5) do not cite Lemma 2 or Theorem 8 and precede Lemma 2 in the paper. Lemma 2(1) is correct (the proof gcd(b−a,p^i)=1, t≤p^i−1≤ℓ is sound).
- **Actual label**: SRC
- **Verdict**: CLARIFY (minor, one word)
- **Reason**: Each dependency statement matches the printed text, and the caveat at `:540-545` states the limited meaning of "not affected", "remains valid" and "can be repaired". The Corollary 8 row still says "Its statement is recoverable" (`:534`), a positive correctness claim about the statement of Corollary 8, and "recoverable" is not among the words the caveat limits. The statement is true (Corollary 6.2 with i=1 gives the k≥p−1 part; the k≤p−1 part is the source's Case 1, whose proof via Lemma 2(1) is sound; exhaustive search at q=2,3,5,7 agrees, computation (c)), but the note proves only the k≥p−1 part itself. I did not re-derive the numerical statements of Theorems 9 and 10; the note says it did not either. (The 2026-10-11 report records an exhaustive agreement for m=5, 7 on 280 cells; I did not re-run that.)
- **Path forward**: Add "recoverable" to the list of limited-meaning words at `:540`, or say "can be derived from the unaffected Case 1 and Case 3 arguments".

### F16: §9 Lean claim
- **Pass**: negative (Lean closure) and positive (statement comparison)
- **Location**: `:554-563`
- **Quote**: "`ModularSchur.no_valid_partition_of_ge_m` in the file `IntegerBridge.lean` (directory `lean/ModularSchur`) of the repository `mysticflounder/modular-schur`, with the consequence `ModularSchur.schurMod_is_greatest`. Both depend only on the axioms `propext`, `Classical.choice` and `Quot.sound`."
- **Stated label**: PROVEN (Lean) for the cap; the rest explicitly "prose mathematics"
- **Evidence present**: `lean/ModularSchur/IntegerBridge.lean:171` `theorem no_valid_partition_of_ge_m (hm : 2 ≤ m) {ℓ k N : ℕ} (hN : m ≤ N) (P : Fin k → Finset ℕ) (hP : IsValidPartitionNat m ℓ k N P) : False`. `IsValidPartitionNat` has `covers`, `disjoint`, `subset ⊆ Ioc 0 N`, `sumFree`; `IsSumFreeIntMod m ℓ S` is `∀ f : Fin ℓ → ℕ, (∀ i, f i ∈ S) → ∀ y ∈ S, (∑ i, f i) % m ≠ y % m`, so repetition is allowed and the class count k is exactly the "at most k, empties allowed" convention. This is the note's phrase "no k-partition of [1,N] with N≥m is ℓ-sum-free modulo m" (the Lean statement is slightly wider: any ℓ, including ℓ<2). `schurMod_is_greatest` (line 183) says any N admitting a valid partition satisfies N ≤ schurMod m k ℓ, where schurMod is a `Nat.findGreatest` capped at m−1, so it is the "cap is lossless" consequence the docstring names. `#print axioms` (scratch file importing `ModularSchur.IntegerBridge`) printed `[propext, Classical.choice, Quot.sound]` for both. The oleans are newer than the sources (olean 2026-12-17, sources 2026-10-05), so the import reflects the current source. `scripts/public-lean-modules.txt` lists `IntegerBridge`, and the file in `mysticflounder/modular-schur` main is byte-identical to the local file (read-only `gh api`, diff empty).
- **Actual label**: PROVEN (Lean)
- **Verdict**: OK
- **Reason**: Statement, location and axiom list match. The project's blueprint reports `[stale]` for both symbols ("build changed since mine — re-run `refs --refresh`"); that is a mining-state flag, not a gap, and my direct `#print axioms` supersedes it for this audit. I did not run `lake build`, so "compiles" rests on the existing oleans.
- **Path forward**: none (optionally run `proof-blueprint refs --refresh` so the blueprint stops reporting stale).

### F17: §9 "SAT-produced coloring that agrees with (5.1)"
- **Pass**: negative
- **Location**: `:549-552`
- **Quote**: "The project also contains a SAT-produced coloring that agrees with (5.1), but no SAT output is needed for the theorem."
- **Stated label**: none (bookkeeping about the repository)
- **Evidence present**: none cited in the note. The artifact exists: `docs/phase2-S8-table.md:90`, "`k=3`: `S_8(3,8)=7`; SAT witness at `n=7` is `[1, 2, 1, 3, 1, 2, 1]`", which is the coloring {1,3,5,7},{2,6},{4} (classes by color index). The same file records UNSAT/cap evidence at n=8.
- **Actual label**: SRC
- **Verdict**: CLARIFY
- **Reason**: A factual claim about a project artifact should name it.
- **Path forward**: Add "(`docs/phase2-S8-table.md`, ℓ=8 section, k=3)" at `:550`.

### F18: §10 completion matrix
- **Pass**: negative and positive
- **Location**: `:577-600`
- **Quote**: "Labels follow one convention. PROVEN (pen-and-paper) means a complete argument in this note with no gap. PROVEN (Lean) means a named Lean 4 declaration that compiles and depends only on the axioms `propext`, `Classical.choice` and `Quot.sound`."
- **Stated label**: n/a (the matrix)
- **Evidence present**: I checked every row. (1) "State the published formula…" is SRC, status "done", load-bearing "Yes": verified against the PDF (F1); this is the only "done" row below PROVEN and it is defined as bookkeeping. (2) "Derive the printed value…" PROVEN-P: correct. (3) Lemma 3.1, (5) hypotheses of the counterexample, (6) {2,6} safe, (7)–(8) Theorem 5.1 and Lemma 1.1, (10) S_8(3,8)=7, (11)–(12) Theorem 6.1/Corollary 6.2, (13) §6.2: each PROVEN-P and verified above. (9) Lean row: PROVEN (Lean), "No (Lemma 1.1 stands without it)": verified (F16). (4) "Locate the failed inference…": hybrid label (F8). (14)–(15) open rows are not claims. The earlier report's finding that Lean and pen-and-paper were merged under "Proven" is fixed.
- **Actual label**: all rows supported at or above their stated labels, except row (4)'s label shape
- **Verdict**: CLARIFY
- **Reason**: (a) Row (4) has a hybrid label (F8). (b) No load-bearing obligation for claims 1–4 is missing, but three groups of mathematical statements in the note have no row: §4.1's relabeling and (4.1)/(4.2) scaling and §4.3 and §7.1 (the surviving subcases), the Section 8 dependency entries and the Example 1 argument, and the Case 3 re-derivation if F14 is adopted. They are marked non-load-bearing by implication but are claims the abstract advertises (`:16-17`). (c) Scope wording of the cap rows. The row at `:593`, "Prove that $[1,N]$ cannot be colored for any $N\ge8$ | … | Lemma 1.1", is worded for the modulus-8 instance and omits "into ℓ-sum-free classes". The Lean row at `:594` calls the general-m declaration "The same universal cap", and the Corollary 6.2 row at `:597` ("Yes for the general correction") uses Lemma 1.1 at every modulus p^i. Lemma 1.1 as proved covers every m≥2, so the evidence supports all three rows, but the obligation text of `:593` is narrower than the evidence and than the load-bearing use, and "same" at `:594` is imprecise (the Lean statement is for general m, the `:593` row for m=8). No row names the general-m cap as an obligation.
- **Path forward**: Split row (4); reword `:593` as "Universal cap: for every m≥2, no partition of [1,N] with N≥m into ℓ-sum-free classes modulo m exists (Lemma 1.1)", and `:594` as "The same cap, for general m, in Lean"; add rows "Surviving and failed subcases (§4.3, §7.1) — PROVEN (pen-and-paper)", "Section 8 dependency entries — Checked against source", and "Example 1: second printed step invalid — PROVEN (pen-and-paper)".

### F19: References [1] and [2]
- **Pass**: negative
- **Location**: `:56-58`, `:623-629`
- **Quote**: "J. Chappelon, M. P. Revuelta Marchena, and M. I. Sanz Domínguez, “Modular Schur numbers,” *Electronic Journal of Combinatorics* **20**(2) (2013), Paper P61, doi:10.37236/2374, arXiv:1306.5635." and "J. D'orville, K. A. Sim, K. B. Wong, and C. K. Ho, “Modular generalizations of Schur numbers,” *Integers* **25** (2025), Paper A62, <https://math.colgate.edu/~integers/z62/z62.pdf>."
- **Stated label**: SRC
- **Evidence present**: Chappelon PDF (SHA-256 `178b7791…3c02`): first page "Jonathan Chappelon", "María Pastora Revuelta Marchena", "María Isabel Sanz Domínguez"; footer "the electronic journal of combinatorics 20(2) (2013), #P61"; title "Modular Schur numbers" (matches). DSWH25 PDF: "#A62 INTEGERS 25 (2025)", "MODULAR GENERALIZATIONS OF SCHUR NUMBERS", authors Jourdan D'orville, Kai An Sim, Kok Bin Wong, Chee Kit Ho (matches initials J., K. A., K. B., C. K.). The attribution "[1, Section 1.1]" for the definition is right (Chappelon §1.1, "Modular generalized Schur numbers", defines Sm(k, l) and l-sum-free modulo m with repetition allowed; the weak variant, which requires distinct elements, is §1.2). The DOI 10.37236/2374 and the arXiv number 1306.5635 are not printed in the archived Chappelon PDF (checked `pdftotext` and `pdfinfo`) and are not in `docs/references/references.json` (neither paper has a registry entry). They are recorded as verified against the publisher landing page and the arXiv API on 2026-08-24 in `docs/references/chappelon-etal-2013.md`. I did not re-fetch them (the task excluded publisher fetches). The DSWH25 first page prints "DOI: 10.5281/zenodo.15756071", which the note does not cite; the URL cited is the one the project record says the PDF was downloaded from.
- **Actual label**: SRC for authors, initials, venue, volume, article number. The DOI and arXiv identifiers are UNCHECKED by this audit.
- **Verdict**: UNCHECKED (could not be verified under the no-fetch rule); non-blocking for this audit
- **Reason**: The identifiers rest on a prior session's record (`docs/references/chappelon-etal-2013.md`), not on an archived document. No edit to the note can clear this finding, and a re-audit under the same rule would reach the same limit. They are not load-bearing for any mathematical claim.
- **Path forward**: Local evidence that would clear it: (a) an entry for each paper in `docs/references/references.json` (the registry the paper-review skill reads) that carries the identifiers, or (b) the arXiv v1 PDF of 1306.5635 archived under `docs/references/` (its margin stamp carries the arXiv number), plus a Crossref or publisher record for the DOI, fetched in a session that is permitted to fetch.

### F20: PDF agrees with the Markdown
- **Pass**: negative
- **Location**: `docs/paper/dswh25-prime-power-correction-note-draft.pdf` (15 pages, pandoc/pdfTeX, created 2026-12-19 18:16:27, six seconds after the Markdown's last modification)
- **Quote**: n/a
- **Stated label**: n/a
- **Evidence present**: `pdftotext -layout` read in full for Sections 1–11 and the References. Section 1, the abstract, equation (2.1), the new paragraph at `:215-220`, §8 (both pages of the table and the caveat paragraph), §9, the 15-row matrix of §10 and the reference list all agree with the Markdown. A word-level comparison of the Markdown prose with the PDF text shows only line-wrap artefacts (split words such as "dis-agreements", "coun-terexample", repeated table headers on each page, and the front-matter field names). The URL in [2] wraps across two lines at "math.colgate.e / du", a typesetting break.
- **Actual label**: n/a
- **Verdict**: OK
- **Reason**: No textual drift.
- **Path forward**: none.

### F21: Stale date field
- **Pass**: negative
- **Location**: `:4` (and the title page of the PDF)
- **Quote**: "date: \"September 2026 — draft\""
- **Stated label**: n/a
- **Evidence present**: The note's current text and PDF are from 2026-12-19; the abstract and §4.1 contain edits after the September date.
- **Actual label**: bookkeeping
- **Verdict**: CLARIFY
- **Reason**: A date header that predates the content misdates the record.
- **Path forward**: Update the date field or drop it for the draft.

### F22: Strengthen candidates
- **Pass**: positive
- **Location**: `:62-75`, `:396-428`, `:467-482`
- **Quote**: "**Lemma 1.1 (universal modulus cap).** For every $m\ge2$, $k\ge1$, and $\ell\ge2$," and "Let $i\ge3$, take $p=2$, choose any even $\ell\ge2^i-1$, and put $k=i$."
- **Stated label**: PROVEN (pen-and-paper)
- **Evidence present**: (a) The proof of Lemma 1.1 uses ℓ≥1 only (ℓ copies of m), and works for m=1; the stated ℓ≥2 and m≥2 are not used. The Lean statement already has only 2≤m. (b) Theorem 6.1's ℓ≥2 is unused (p∤(ℓ−1) excludes ℓ=1). (c) The note proves the contradiction to the printed middle branch only for p=2. It also fails at odd p: exhaustive search shows the maximum N with a valid 5-coloring of [1,N] modulo 27 for ℓ=26 is 17, and the printed formula (p=3, i=3, k=5, u=4) gives 11. (The 2026-10-11 report records the same instance and q=32, k=3,4.) Only one odd-prime instance was checked by me, so this is EMPIRICALLY VERIFIED on that instance, not a family.
- **Actual label**: n/a
- **Verdict**: STRENGTHEN CANDIDATE
- **Reason**: These are optional strengthenings. They are not required for the labels to be accurate.
- **Path forward**: (a) State Lemma 1.1 for ℓ≥1 if the Lean statement is to be matched. (c) A general odd-p family needs a new argument (valid colorings with k=i(p−1)−1 colors reaching beyond the printed value); the evidence so far is the single instance above plus the 2026-10-11 instances.

### F23: "interchangeable once a coloring exists"
- **Pass**: negative
- **Location**: `:54-55`
- **Quote**: "Allowing empty colors makes “at most $k$” and “exactly $k$” interchangeable once a coloring exists."
- **Stated label**: none
- **Evidence present**: With empty classes allowed (Chappelon §1.1 "k-partition … subsets of S", DSWH25 §1.1 "some of the Si could be empty sets", Lean `Fin k → Finset ℕ`), a partition into at most k non-empty sets and a partition into exactly k possibly-empty sets are the same object. The qualifier "once a coloring exists" is unnecessary: if "exactly k" meant k non-empty classes, interchangeability would fail for N<k, not only when no coloring exists.
- **Actual label**: definitional remark
- **Verdict**: CLARIFY
- **Reason**: The qualifier suggests a condition that is not the relevant one.
- **Path forward**: Say "Because empty colors are allowed, a partition into at most k sets is a k-partition with some empty parts."

## Weasel words

Searched `:1-629` of the target for the four banned terms of the project rule (the noun and adjective for interderivability, the phrase for identity of statements, and the prose abbreviation for a two-way implication) and for the proof-context list: clearly, obviously, trivially, "it follows", "one can show", similarly, WLOG, "without loss", presumably, likely, "we believe", "it seems", appears, should, immediate.

- Banned prose words: none found. "precisely when" (`:135`) is a theorem statement backed by two separately proved directions; "implies the other" (`:217`) states both directions explicitly.
- `:238` "The coefficient itself can certainly be divisible by $p$." Supported by the explicit instance A=2 at a=2, b=6 (§4.4). Acceptable; a forward reference would be better.
- `:313` "The next subsection rules that out completely." Supported by §4.5 (all repetition patterns). Acceptable.
- `:368` "The proof is exhaustive despite its short length." Supported (parity, count r, unique repeated sum), verified by exhaustive enumeration.
- `:524`, `:534` "should" is advice about repairing the source, not a proof step.
- `:8-9` "the smallest counterexample produced by the present analysis": F11.
- `:55` "once a coloring exists": F23.

## Scope conflation

- §4.3 and §7.1 state both p∤(ℓ−1) and ℓ≥p^i−1 where the bound t≤ℓ is used, and Theorem 6.1 / Corollary 6.2 state p∤(ℓ−1) only and say so (`:443-444`). No conflation.
- `:8-9` and `:16-17`: the abstract's scope words ("smallest", "claim-by-claim") exceed what the note proves or tabulates (F11, F13).
- `:589`: the matrix mixes a statement about a source's wording with a statement about validity (F8).
- The Lean claim is correctly scoped: it covers Lemma 1.1 only, and the note says the full correction is not Lean-verified (`:560-563`).

## Lean sorry graph

- `ModularSchur.no_valid_partition_of_ge_m` (`lean/ModularSchur/IntegerBridge.lean:171`): axioms `[propext, Classical.choice, Quot.sound]`, no `sorryAx`.
- `ModularSchur.schurMod_is_greatest` (`:183`): the same axiom list; it calls the first declaration and `Nat.le_findGreatest`.
- Dependencies: `IsSumFreeIntMod`, `IsValidPartitionNat` (structures, `:33-41`), `schurMod` (`Nat.findGreatest` with `open Classical`, `:47`), and `ModularSchur.Basic`, `ModularSchur.Partition` imports. No `native_decide`, `unsafe`, `implemented_by` or `extern` appears in the file.
- Scope note: `schurMod` builds the cap m−1 into its definition; the content of `schurMod_is_greatest` is that no N≥m admits a valid partition, which is `no_valid_partition_of_ge_m`. The note's phrasing "with the consequence" is accurate.
- The project blueprint (a project-internal index, not published here) lists both symbols as `[stale]` (mining state is older than the build). I did not refresh it.

## Underclaims

- F14: the Case 3 row can state that Corollary 6.2 re-derives the numerical conclusion under p∤(ℓ−1), and that the source's color threshold is not minimal for i≥3. RESTATE.
- F11: the minimality of the S_8(3,8) counterexample is provable in a few lines and is hedged instead (STRENGTHEN CANDIDATE; the argument is mine and unaudited).
- Lean: the claim "valuation-layer theorem … presently prose mathematics" and the matrix row "Formalize the full correction in Lean | Not done" are confirmed, not assumed. Searches: `rg` over `lean/ModularSchur` for `schurMod 8 3`, `schurModResidue 8 3`, `S_8(3`, `valuation`, `padicValNat`; a name search of `theorem …schurMod…` declarations for prime/pow/layer/valuation; a search of the project's Lean documentation index on the colouring statement; and the project's comparator table (a project-internal record, not published here; 12 structural theorems: the closed form `schurMod_eq` for `k ≥ m/gcd(m,ℓ−1)−1`, the cap, the residue bridge, the singleton criterion and the `k=1` formulas). None states S_8(3,8)=7, Theorem 6.1 or Corollary 6.2. `schurMod_eq` gives S_{p^i}(k,ℓ)=p^i−1 only for k≥p^i−1, a weaker range than Corollary 6.2. The search is bounded by those names and is not a proof of absence.

## Strengthen candidates

- F22(a) Lemma 1.1 for ℓ≥1 (and any m); F22(b) Theorem 6.1 without ℓ≥2.
- F22(c) Odd-prime counterexamples to the printed middle branch: one instance verified here (q=27, ℓ=26, k=5, exact 17, printed 11). A family needs a new argument.
- Sharpness of k=i(p−1): not claimed by the note. Informational computation: S_8(2,ℓ)=3, S_16(3,ℓ)=7, S_9(3,ℓ)=5, below p^i−1, for the tested ℓ. The 2026-10-11 report records that for small ℓ the threshold is not sharp (S_25(4,2)=24). Because the note claims no sharpness and says the lower range is open (`:508-520`), this is information only.

## Label drift

No base commit was supplied. I did not run any git command (the checkout is shared). Not assessed.

## Computation record

All code is my own, stdlib only, run as `nice -n 19 uv run --no-project python -I <script>` from a scratch directory; the scripts and extracts were deleted at the end of the audit, so this section is the record. One Bash call at the start of the audit accidentally launched system `python3` with an empty heredoc (no script text, no computation, no output); everything else went through `uv`. The solver-free scope is finite; none of it proves a general claim.

**(a) S_8(3,8)=7 and the printed value 5** (EMPIRICALLY VERIFIED, scope: modulus 8).
- Two independent ℓ-sum-free tests for a set C modulo m: iterated Minkowski sumset, and enumeration of all multisets of size ℓ (`combinations_with_replacement`). Differential test on all 127 non-empty subsets of [1,7] for ℓ ∈ {2,3,7,8,9,10,12}: 889 (subset, ℓ) pairs, 0 disagreements. Safe-subset counts for ℓ=8,10,12 are all 19; for ℓ=9 (ℓ≡1 mod 8) it is 0, which confirms the checker can return "unsafe".
- Direct 2^8 enumeration of {2,6}: 8-fold sums mod 8 are {0,4}. (4.1) 4t≡2 (mod 8) and (4.3) 2t≡1 (mod 4) have no solution t in 0..7.
- {1,3,5,7}, {2,6}, {4}, {2}, {6} are 8-sum-free mod 8; {2,4} and {2,4,6} are not.
- Full 3^N enumeration for N=1..8: valid partitions into ≤3 safe classes exist for N≤7 and not for N=8. S_8(3,8)=7.
- Exact S_8(k,ℓ), k=1..7, ℓ ∈ {8,10,…,20}: values 1,3,7,7,7,7,7 for every ℓ. Printed Theorem 8: 1,3,5,7,7,7,7. The only mismatch is k=3.

**(b) The classes C_{j,r}** (EMPIRICALLY VERIFIED, scope: all 44 prime powers q=p^i≤128, every ℓ with 2≤ℓ≤3q).
- For each q the classes are built from the definition (6.1). Checks: they partition [1,q−1]; there are exactly i(p−1), all non-empty; each element has v_p(x)=j and (x/p^j) mod p=r.
- For each ℓ with p∤(ℓ−1): every class is ℓ-sum-free mod q, using two independent sumset implementations (iterated, and binary exponentiation on bitmasks) that must agree on every instance. 6495 (q,ℓ) instances, 0 failures, 0 disagreements.
- Negative control: for each ℓ with p | (ℓ−1), 688 instances, at least one class fails in all 688 (including q=8, ℓ=3,5,7,9, and q=9, ℓ=4,7,10,13, where every class fails). The checker can fail.

**(c) Informational comparison with the printed Theorem 8** (EMPIRICALLY VERIFIED on the scope; not a claim of the note): exhaustive exact S_q(k,ℓ) for q ∈ {2,3,4,5,7,8,9} and q=16 (k≤6), five admissible ℓ values each, ℓ≥q−1. Printed branches 1 and 3 agree everywhere tested. Branch 2 disagrees only at (q=8,k=3) and at q=16, k=3,4,5,6 (exact 7,15,15,15 versus printed 5,7,9,11). q=4 and q=9: no disagreement. This supports the F11 minimality argument and the F15 claims "Case 1 and Case 3 not affected".

**(d) Odd-prime instance** (EMPIRICALLY VERIFIED on one instance): DFS over 5-colorings of [1,N] mod 27 with ℓ=26: valid for N=17, none for N=18. Printed value for (p,i,k)=(3,3,5): u=4, 4·3−1=11.

**(e) Lean**: scratch file `import ModularSchur.IntegerBridge` with `#print axioms` for both declarations, run as `cd lean && LEAN_NUM_THREADS=2 nice -n 19 lake env lean <file>`; both printed `[propext, Classical.choice, Quot.sound]`. No `lake build` was run.

**(f) Source and PDF checks**: `pdftotext -layout` of `docs/references/dorville-etal-2025.pdf` (SHA-256 verified, 19 pages), `docs/references/chappelon-etal-2013.pdf` (SHA-256 verified, 26 pages) and the note's PDF (15 pages). Public-repository file identity: `gh api repos/mysticflounder/modular-schur/contents/lean/ModularSchur/IntegerBridge.lean`, decoded and diffed against the local file (identical).

**Not checked**: the DOI and arXiv identifiers of [1] against any primary record (F19); the numerical statements of Theorems 9 and 10 (not re-run); the full public repository state beyond this one file; `lake build` of `IntegerBridge.lean`; the git history and diff of the note (no git command was run).

**Process notes**: (1) Two no-op invocations of system `python3` (an empty heredoc, and `python3 -c 1`) occurred in Bash calls; neither ran any script or computation. Every computation above ran through `uv run --no-project python -I`. (2) One read-only `gh api repos/mysticflounder/modular-schur/contents/lean/ModularSchur/IntegerBridge.lean` call fetched the public copy of that file for comparison; nothing was written to any remote. (3) No git command was run, no existing file was edited, and the only file created in the repository is this report. The scratch files were deleted at the end.

## Required before CERTIFIED

Blocking (the task's rule: CERTIFIED needs every finding OK):

1. F8: quote the printed sentence at `:234-235` verbatim, mark "a solution would then force" as the note's reconstruction, and split the matrix row at `:589` into one SRC row and one PROVEN (pen-and-paper) row.
2. F13: make the §8 coverage match the abstract. Either add rows for the introduction's Theorem 8 sentence, the post-Theorem-8 remark on S_4, and the Concluding Remarks on S_8 and S_9, or reword `:16-17` and the §8 introduction as an account of the items examined. Use the source's name "Problem 1".
3. F12: quote the printed Example 1 sentence ("no two numbers from {2,4,6,8} can belong to the same 8-sum-free set modulo 8") instead of "all of 2,4,6,8 must be singletons".
4. F18: reword `:593-594` so the cap obligation is stated for every m≥2 (and in Lean for general m); add matrix rows for §4.3/§7.1, the §8 entries and the Example 1 second step.
5. F15: add "recoverable" to the limited-meaning list at `:540`, or reword the Corollary 8 row at `:534`.
6. F17: name `docs/phase2-S8-table.md` (ℓ=8 section, k=3) for the SAT coloring at `:550`.
7. F1: state at `:113-115` that i=3≥2, 2≤u=3≤4, and that k=3 lies outside the first and third branches.

Non-blocking (skill rule; none of these affects a label's accuracy):

- F11: the minimality of (2,3,8,3) is provable; either keep the hedge or add the short argument (and have it audited).
- F14: state that Corollary 6.2 re-derives the numerical conclusion of the source's Case 3 (p+p^{i−1}−2 ≥ i(p−1)).
- F22: Lemma 1.1 for ℓ≥1; the odd-prime instance q=27, ℓ=26, k=5.
- F21, F23: update the date field; reword "once a coloring exists".
- F19 (UNCHECKED): local evidence that would clear it is a registry entry in `docs/references/references.json` carrying 10.37236/2374 and 1306.5635, or an archived arXiv v1 PDF plus a Crossref or publisher record fetched in a session permitted to fetch.
- F16: optionally run `proof-blueprint refs --refresh` so the blueprint stops reporting both declarations as stale.
