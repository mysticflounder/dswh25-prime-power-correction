# Math Skeptic Audit: DSWH25 prime-power correction note

**Target**: `docs/paper/dswh25-prime-power-correction-note-draft.md`
**Date**: 2026-10-11
**Verdict**: NEEDS WORK
**Claims audited**: 23

## Summary

The four headline claims (`:24-33`) hold. Each has a complete pen-and-paper
proof in the note, and this audit found no gap in any of them. Claim 4
(Theorem 6.1 and Corollary 6.2, `:381-426`) is the strongest result and has
a short proof with no gaps. Independent computation agrees with all four
claims on the finite scope stated below.

The verdict is NEEDS WORK because of secondary statements, not because of
claims 1–4:

- one Lean claim names no declaration: `:534`, F13;
- the completion matrix does not say which "Proven" rows are pen-and-paper
  and which are Lean: `:552-567`, F14;
- some rows of the downstream table make positive "recoverable" claims, and
  the note's limited-meaning caveat does not cover them: `:515-519`, F11;
- Lemma 1.1 has a small unstated step: F5.

F9's false remark at the original `:486-487` was corrected on 2026-10-20.
Section 7.1 now states both hypotheses, describes pairs rather than elements,
and distinguishes the bounded mixing argument from Theorem 6.1. The original
finding is retained below with its resolution; the other findings remain open.

The note claims no sharpness for the threshold `k = i(p−1)`, and correctly so.
Computation shows that the threshold is not sharp for small `ℓ` (see
"Computation").

Source check. The archived journal PDF `docs/references/dorville-etal-2025.pdf`
has SHA-256 `d76426b7…13388`, which matches `:544`. I read Lemma 2,
Theorem 8, Corollary 8, Example 1, and the citations of Theorem 8 and
Corollary 8 in Theorems 9 and 10 directly from this PDF (`pdftotext`).

## Findings

### F1: Claim 1, printed middle branch gives S_8(3,8) = 5
- **Location**: `:24-26`, `:72-111`
- **Quote**: "The printed middle branch of Theorem 8 in D'orville--Sim--Wong--Ho (2025, pp. 11--12) gives $S_8(3,8)=5$."
- **Stated label**: Proven (`:555`)
- **Evidence present**: transcription (2.1) at `:81-91`. I checked it against the PDF. The source has "Suppose l ≥ p^i − 1 and l ≢ 1 (mod p)" and "up − 1, if k = p + (u − 2), i ≥ 2 and 2 ≤ u ≤ p^{i−1}". With p=2, i=3, k=3 this gives u=3 and the value 5. The theorem is on pp. 11–12 of the PDF.
- **Actual label**: PROVEN (transcription plus arithmetic)
- **Verdict**: OK
- **Reason**: The hypotheses (8 ≥ 7, 8 even) and the arithmetic are correct.

### F2: Claim 2, Lemma 2(2) is false
- **Location**: `:27-29`, `:270-315`
- **Quote**: "Its supporting Lemma 2(2) is false. The pair $a=2$, $b=6$ satisfies all hypotheses of that lemma at $p=2$, $i=3$, and $\ell=8$, but $\lbrace 2,6\rbrace $ is $8$-sum-free modulo $8$."
- **Stated label**: Proven (`:558-559`)
- **Evidence present**: the hypothesis check at `:276-283` matches the source statement ("gcd(k1,p)=1=gcd(k2,p), a=k1p^{j1}, b=k2p^{j2} where j1,j2 ≥ 1, and 1 ≤ a < b ≤ p^i"). §4.5 computes the full sumset: 6r+2(8−r)=16+4r ≡ 0 or 4 (mod 8). This covers every repetition pattern. Both of my sum-free checkers agree that {2,6} is 8-sum-free mod 8.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: The proof is complete, and the counterexample alone refutes the lemma.

### F3: Claim 3, S_8(3,8) = 7
- **Location**: `:30-31`, `:319-356`
- **Quote**: "$$\boxed{S_8(3,8)=7.}$$"
- **Stated label**: Proven (`:562`)
- **Evidence present**: Theorem 5.1. The three classes {1,3,5,7}, {2,6}, {4} are checked with repetition (parity, the count r, and 8·4 ≡ 0). The upper bound is Lemma 1.1. My exhaustive backtracking gives S_8(3,8)=7 and S_8(4,8)=7. `docs/phase2-S8-table.md:90` records the SAT witness `[1, 2, 1, 3, 1, 2, 1]`, which is the coloring (5.1), as `:530` says.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: The proof is complete. (The Lemma 1.1 step in F5 is only a missing sentence.)

### F4: Claim 4, Theorem 6.1 and Corollary 6.2
- **Location**: `:32-33`, `:363-426`
- **Quote**: "if $p\nmid(\ell-1)$, then $$\boxed{S_{p^i}(k,\ell)=p^i-1\quad(k\ge i(p-1)).}$$" and "If $p\nmid(\ell-1)$, every class $C_{j,r}$ in (6.1) is $\ell$-sum-free modulo $p^i$."
- **Stated label**: Proven (`:563-564`), and explicitly not Lean (`:535-538`)
- **Evidence present**: The proof at `:385-413` is correct. Each element of C_{j,r} is ≡ p^j r (mod p^{j+1}), so x_1+⋯+x_ℓ − y ≡ (ℓ−1)p^j r (mod p^{j+1}). This is nonzero because p ∤ (ℓ−1)r, and j+1 ≤ i. The argument uses no WLOG and no "clearly", and it handles repeated summands because each summand is reduced separately. The classes partition [1,p^i−1]: every C_{j,r} is nonempty (it contains p^j r < p^i), and there are exactly i(p−1) of them. Corollary 6.2 then follows from Lemma 1.1 and from empty colors being allowed (`:54-55`). The DSWH definition also allows empty parts ("some of the Si could be empty sets").
- **Actual label**: PROVEN (pen-and-paper); also EMPIRICALLY VERIFIED on the scope under "Computation"
- **Verdict**: OK
- **Reason**: The proof is complete. One small point: the restatement at `:32-33` omits "p prime, i ≥ 1". These hypotheses are in the abstract (`:13`) and in Theorem 6.1 (`:381-382`). Restating them at `:32` would make the target section self-contained (optional). The note claims no minimality of `i(p−1)` (`:492-502`, `:515`), so the sharpness question does not arise.

### F5: Lemma 1.1 (universal modulus cap)
- **Location**: `:59-70`
- **Quote**: "Hence $[1,m]$ has no valid coloring, regardless of the number of colors. $\square$"
- **Stated label**: Proven (`:561`)
- **Evidence present**: pen-and-paper proof. The Lean counterpart exists but the note does not name it (see F13).
- **Actual label**: PROVEN (pen-and-paper), with one unstated step
- **Verdict**: CLARIFY
- **Reason**: S_m(k,ℓ) ≤ m−1 needs every N ≥ m to fail, not only N = m. The same argument works because m ∈ [1,N]. Restriction also works, because a subset of an ℓ-sum-free set is ℓ-sum-free. The proof states neither. Fix: change "[1,m]" to "[1,N] for every N ≥ m".

### F6: Lemma 3.1 (linear congruence criterion) and its two cases
- **Location**: `:122-154`
- **Quote**: "has an integer solution precisely when $g$ divides $B$."
- **Stated label**: Proven (`:556`)
- **Evidence present**: Both directions are proved (`:129-148`). The edge case A = 0 works: then g = M, A' = 0, M' = 1.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: The proof is complete. Each direction is stated separately.

### F7: Reconstruction of the source's step and the logical error
- **Location**: `:189-240`
- **Quote**: "The printed proof considers the possibility $p\mid A$. It observes that a solution would then force $p\mid B$, and says that this case “cannot occur.”"
- **Stated label**: Proven by source reconstruction (`:557`)
- **Evidence present**: The source PDF reads: "If gcd(k2p^{j2−j1} − k1, p) = p, then we must have k1(l − 1) ≡ 0 (mod p). … So, this case cannot occur." The paraphrase is accurate. The relabeling at `:189-194` is justified: the conclusion does not depend on the order of the two elements, and the source makes the same assumption ("We may assume that i ≥ j2 ≥ j1"). The derivation of j1 < i at `:192-194` is correct.
- **Actual label**: PROVEN (source reading plus Lemma 3.1)
- **Verdict**: CLARIFY (minor)
- **Reason**: `:196-198` says the congruence "becomes" (4.2) after division by p^{j1}. §4.2 and §4.4 use the direction (4.1) ⇒ (4.2), to show that no solution exists. §4.3 (`:250-254`) uses the reverse direction (4.2) ⇒ (4.1), to build a forbidden sum. Both directions hold, because multiplying the congruence and its modulus by p^{j1} reverses the division, but the note does not say this. Add one sentence. This step does not carry weight for claims 1–4.

### F8: §4.3 surviving and failed subcases
- **Location**: `:244-268`
- **Quote**: "It fails exactly where two numbers have the same valuation and the same normalized nonzero residue modulo $p$."
- **Stated label**: implicit Proven
- **Evidence present**: unit-coefficient argument plus the bound t < p^{i−j1} ≤ p^i − 1 ≤ ℓ (`:250-254`)
- **Actual label**: PROVEN (pen-and-paper), under the source's hypothesis ℓ ≥ p^i − 1, which `:252-253` invokes
- **Verdict**: OK
- **Reason**: The section states its hypotheses, and the argument is complete under them.

### F9: §7.1 "collect precisely" remark
- **Location**: `:486-487`
- **Quote**: "The valuation classes $C_{j,r}$ collect precisely the elements for which the published mixture can fail under $p\nmid(\ell-1)$."
- **Stated label**: implicit Proven
- **Evidence present**: §4.3. But §4.3 assumes ℓ ≥ p^i − 1, and this sentence states only p ∤ (ℓ−1).
- **Actual label**: false as written. It is correct with the added hypothesis ℓ ≥ p^i − 1, and with "pairs" in place of "elements".
- **Verdict**: CLARIFY
- **Reason**: "Precisely" includes the converse: for a pair in two different classes, the mixture succeeds. That converse needs t ≤ ℓ. The hypothesis p ∤ (ℓ−1) alone does not give t ≤ ℓ. Counterexample: p=3, i=3, ℓ=2, a=3, b=6. These lie in different classes, C_{1,1} and C_{1,2}. Then (4.2) reads t ≡ −1 (mod 9), so the least t ≥ 0 is 8 > ℓ, and the mixture fails. (For p=2, i=3, ℓ=2, a=2, b=4: t ≡ 3 (mod 4) > 2.) The remark does not carry weight for any boxed claim. Fix: add "and ℓ ≥ p^i − 1", and say "pairs".

**Resolution (2026-10-20): RESOLVED.** Section 7.1 now assumes both
`p ∤ (ℓ−1)` and `ℓ ≥ p^i−1`, states the bound `0 ≤ t ≤ ℓ`, and describes
failure of the displayed mixture for pairs in one common valuation class.
It treats the endpoint `p^i` separately and preserves Theorem 6.1's weaker
hypotheses. The note's PDF was regenerated from the corrected source.

### F10: §6.2 infinite family
- **Location**: `:454-467`
- **Quote**: "Hence (6.4) and (6.5) disagree for every such $i$ and $\ell$."
- **Stated label**: Proven (`:565`)
- **Evidence present**: With p=2 and k=i, the middle branch gives u=i, and 2 ≤ i ≤ 2^{i−1} for i ≥ 3. The value k=i is not in the third branch's range k ≥ 2^{i−1}. The inequality 2^i−1 > 2i−1 holds for i ≥ 3. The SAT computation confirms S_{2^i}(i,ℓ)=2^i−1 for i=3,4,5 and the even ℓ in the scope below.
- **Actual label**: PROVEN (pen-and-paper)
- **Verdict**: OK
- **Reason**: Complete.

### F11: §8 downstream table, rows that claim recoverability
- **Location**: `:515-519`, caveat at `:522-525`
- **Quote**: "| Theorems 9 and 10 | Numerical conclusions are recoverable; citation chain needs repair | …"
- **Stated label**: implicit Proven (a positive correctness claim about results the note does not re-audit)
- **Evidence present**: Corollary 8 can be recovered from Case 1 and Case 3. I checked both proofs: Case 1 uses only Lemma 2(1), whose proof is sound, and Case 3 uses residue classes plus singletons. The caveat at `:522-525` limits only "Not affected", not "recoverable" or "remains valid". My exhaustive computation agrees with every printed value of Theorem 9 (m=5) and Theorem 10 (m=7) for 1 ≤ ℓ ≤ 20 and 1 ≤ k ≤ 7 (280 cells, 0 mismatches).
- **Actual label**: for the dependency through Corollary 8: PROVEN (pen-and-paper). For the full numerical statements of Theorems 9 and 10: EMPIRICALLY VERIFIED on the scope above (this audit); the note does not re-audit them.
- **Verdict**: CLARIFY
- **Reason**: Extend the limited-meaning caveat to the rows at `:515`, `:516`, `:517`, and `:519`. Or say "the dependency on Corollary 8 can be repaired" rather than "numerical conclusions are recoverable".

### F12: §8 Example 1 row describes only one of two invalid steps
- **Location**: `:517`
- **Quote**: "The claim that all of $2,4,6,8$ must be singletons uses the false Lemma 2(2)."
- **Stated label**: Proven (source reading)
- **Evidence present**: The source continues: "Combining this with part 1 of Lemma 2, we infer that the only way to partition [1, 8] … is to put each number in a singleton." This step is also invalid if Lemma 2(2) is granted, because Lemma 2(1) does not separate 1, 3, 5, 7, which share the safe class {1,3,5,7}.
- **Actual label**: correct but incomplete
- **Verdict**: CLARIFY (minor)
- **Reason**: The row is accurate as far as it goes. A correction note benefits from naming the second invalid step as well.

### F13: §9 Lean claim names no declaration
- **Location**: `:534`
- **Quote**: "The generic universal cap has a Lean 4 proof in the accompanying repository."
- **Stated label**: Lean-formalized
- **Evidence present**: none in the note. The matching declaration is `ModularSchur.no_valid_partition_of_ge_m` (`lean/ModularSchur/IntegerBridge.lean:171`), with `schurMod_is_greatest` (`:183`). That file contains 0 `sorry` (grep). Note that `schurMod` (`IntegerBridge.lean:47`) builds the cap into its definition through `Nat.findGreatest … (m - 1)`. I did not build the file and did not run the transitive axiom audit.
- **Actual label**: Lean claim plausible, not audited here. Lemma 1.1 is PROVEN (pen-and-paper) without it.
- **Verdict**: CLARIFY
- **Reason**: A Lean-backed claim must name the lemma. The note's results do not depend on this claim.

### F14: §10 completion matrix: "Proven" does not distinguish pen-and-paper from Lean, and labels a transcription "Proven"
- **Location**: `:552-567`
- **Quote**: "| State the published formula and its hypotheses | Proven by source audit | …" and "| Prove that $[1,8]$ cannot be colored | Proven | Lemma 1.1 | Yes |"
- **Stated label**: Proven (every row)
- **Evidence present**: §9 (`:534-538`) says in prose that only the cap is Lean-formalized
- **Actual label**: pen-and-paper for every row. Lean also exists for the cap (F13). The transcription row is bookkeeping.
- **Verdict**: CLARIFY
- **Reason**: Automatic flag: the summary table merges Lean and pen-and-paper results under one "Proven" label. Mark each row "pen-and-paper" or "Lean (name)". Relabel the transcription row "checked against source".

### F15–F23: other statements checked, all OK
- `:100-111` hypotheses and u = 3: OK.
- `:150-154` the two consequences of Lemma 3.1: OK.
- `:217-218` p ∤ B: OK.
- `:285-294` 4t ≡ 2 (mod 8) ⇒ 2t ≡ 1 (mod 4), which has no solution: OK.
- `:378-379` partition and class count: OK.
- `:428-429` no use of ℓ ≥ p^i−1: OK.
- `:445-450` p=2 specialization (ℓ even ⇒ 2 ∤ ℓ−1): OK.
- `:512-514`, `:518`, `:520` (Lemma 2(2), Theorem 8 as a whole, Case 1, Theorems 6 and 7): OK. Case 1 cites only "part 1 of Lemma 2". Theorems 6 and 7 come before Lemma 2 in the PDF and do not cite it.
- `:515` Case 3: the construction is valid (S_j* classes plus singletons by Lemma 1, giving p+p^{i−1}−2 classes) and is implied by Corollary 6.2, because (i−1)(p−1) ≤ p^{i−1}−1. OK.

## Computation

All code is my own and stdlib only. It ran with `nice -n 19 uv run --no-project python`, and the solver was CaDiCaL 3.0.0 (a local build). Every UNSAT used as evidence was replayed by the `drat-trim` checker (a local build). The scripts were in session scratch and were deleted after the audit, so this section is the record. To rebuild them, follow the descriptions here. Process note: I made one text substitution in a scratch script with system `python3`, not through `uv`. It was not a computation.

**Encoding.** Variables x(n,c) give the color of each n. Variables R(t,s,c) mean "residue s is a t-fold sum in class c". The clauses are: x(n,c) → R(1,n mod m,c); R(t,s,c) ∧ x(n,c) → R(t+1,s+n,c); R(ℓ,s,c) → ¬x(n,c) for n ≡ s; at least one color for each n; and x(1,1) for symmetry. Both directions hold. A valid coloring, with R set to exact reachability, satisfies the CNF. In any satisfying assignment, R contains exact reachability (by induction on t), so the last clause makes the coloring valid. Every SAT model was re-checked by two independent sum-free checkers (a bitmask sumset and a set-based DP).

**Encoder validation.**
- The two checkers agree on 4000 random (C, ℓ, m).
- SAT agrees with exhaustive backtracking on all 224 cases with m ≤ 9, k ≤ 4, 2 ≤ ℓ ≤ 8 (SAT at N = S, UNSAT at N = S+1).
- The printed DSWH Theorem 9 and Theorem 10 values match the exhaustive values on 280 cells.
- Brute force gives S_8(4,8) = 7 (DSWH Example 1).

**Claim 4: scope of the empirical check.**
- (A) Direct check of the note's classes (6.1). It covers every prime power q = p^i ≤ 512 (117 moduli) and every ℓ with 2 ≤ ℓ ≤ 3q and p ∤ (ℓ−1): 73,611 (q, ℓ) pairs. Every class is ℓ-sum-free mod q. Control: for every one of the 2,502 pairs with p | (ℓ−1), at least one class fails, so the check can detect failure.
- (B) SAT, which does not use the note's coloring. It sets k = i(p−1) for q ∈ {2, 4, 8, 16, 32, 3, 9, 27, 5, 25, 7, 49}. It covers every ℓ with p ∤ (ℓ−1) in [2, 2q+2] for q ≤ 27, and in [2, q+2] for q = 32 and 49. That is 212 (q, ℓ) pairs. In every pair [1, q−1] is SAT with a validated model, and [1, q] is UNSAT with a DRAT-verified proof.

**Threshold k = i(p−1) − 1.** This is information only; the note makes no sharpness claim. The table gives exact values with DRAT-verified UNSAT bounds, for q ∈ {8, 9, 16, 25, 27, 32}:

| q | ℓ | S_q(i(p−1)−1, ℓ) | q−1 |
|---|---|---|---|
| 8 | 8, 10 | 3 | 7 |
| 9 | 8, 9, 11, 12 | 5 | 8 |
| 16 | 16, 18 | 7 | 15 |
| 25 | 24, 25, 27, 28 | 19 | 24 |
| 27 | 26, 27, 29, 30 | 17 | 26 |
| 32 | 32, 34 | 15 | 31 |
| 9 | 2 | 8 | 8 |
| 32 | 2 | 31 | 31 |
| 27 | 2, 3 | 26 | 26 |
| 25 | 2, 3, 4, 5 | 24 | 24 |

On the tested ℓ ∈ [q−1, q+3], the threshold is sharp. For small ℓ (the last four rows), p^i − 1 is reached with fewer than i(p−1) colors, so the threshold is not sharp. Also, S_25(4,2) = 24 and S_25(5,3) = 24 hold below the threshold. This agrees with the note's statement that the lower range is open (`:492-502`).

**Other comparisons with the printed middle branch.** These are information only, for ℓ ∈ [q−1, q+3]:
- The branch agrees with the exact values at q = 9 (k = 3), q = 25 (k = 5, 6, 7), and q = 27 (k ≤ 4).
- It disagrees at q = 16, k = 3 (exact 7, printed 5); q = 32, k = 3 (7 vs 5); q = 32, k = 4 (15 vs 7); and q = 27, k = 5 (17 vs 11).
- The case q = 27, ℓ = 26, k = 5 is an odd-prime counterexample. It is not covered by §6.2, which treats p = 2 only. Among q ∈ {4, 8, 9}, the only disagreement in this ℓ range is the note's S_8(3,8). In particular, S_8(2,8) = 3 agrees with the printed value.

## Weasel words

`:223` "The coefficient itself can certainly be divisible by $p$." This is supported later by an explicit instance: A = 2 at a=2, b=6 (`:285-289`). It is acceptable, and a forward reference would be better. There is no "clearly", "obviously", "trivially", "one can show", "similarly", "presumably", or unjustified WLOG in the proof text. "should" at `:506` and `:516` is advice, not a proof step. The words "equivalent", "equivalence" and prose "iff" do not occur. "precisely" at `:127` is backed by a two-direction proof. "precisely" at `:486` is F9.

## Scope conflation

Only F9 conflates scope: it drops the hypothesis ℓ ≥ p^i − 1 inside a statement that says "precisely". Claim 4 correctly drops ℓ ≥ p^i − 1 (`:428-429`), and its proof does not use it.

## Lean sorry graph

The note claims Lean only for the cap (`:534`). I located the matching declaration (F13) and found no `sorry` in `IntegerBridge.lean` or `Basic.lean` by grep. I ran no build and no transitive axiom audit. Nothing in claims 1–4 depends on Lean.

## Upgrade drift

No base commit was given. Not assessed.

## Required before CERTIFIED

1. F9: **RESOLVED 2026-10-20.** Section 7.1 now states `ℓ ≥ p^i−1` and describes pairs; see the resolution under F9.
2. F14: mark each completion-matrix row "pen-and-paper" or "Lean (declaration)", and relabel the transcription row.
3. F13: name `ModularSchur.no_valid_partition_of_ge_m`, or delete the Lean sentence.
4. F11: extend the `:522-525` caveat to the "recoverable" and "remains valid" rows.
5. F5 and F7: add the one-sentence steps (every N ≥ m; both directions of the (4.1)/(4.2) scaling).

Optional: restate "p prime, i ≥ 1" at `:32` (F4), and name the second invalid Example 1 step (F12). The missing LaTeX backslashes (`gcd`, `qquad`) at the original `:171`, `:212`, and `:279-280` were corrected on 2026-10-20.
