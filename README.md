# A correction to a prime-power formula for modular Schur numbers

This repository holds a note by Adam McKenna (2026) that corrects Theorem 8 and Lemma 2(2) of
J. D'orville, K. A. Sim, K. B. Wong and C. K. Ho, "Modular generalizations of Schur numbers",
*Integers* 25 (2025), #A62. It also holds the PDF of the note and the five audit reports on it.

Version 1.0.0 of the note is published here. It is the text that the fourth audit pass of
2026-12-19 certified (see "Audit status" below). Relative to the source project's committed
version of 2026-12-19 (`d3a875371`), whose date field read "December 2026 — draft", it differs in
the date line (the word "draft" was removed), in four edits to Sections 8 and 10 that repair the
three findings of the third audit pass, and in the notation rewrites described under Provenance.

AI assistance: the note and the audit reports were produced with AI assistance, and the five
audits were performed by model agents, not by human referees. The audit reports are written in
the first person and name no model. The commit records of the source project name two models as
co-authors: Claude Sonnet 5.5 (Anthropic) on the commits of 2026-12-19 that revised the note after
two audits and added the first two reports of that date (`d3a875371`), removed the word "draft"
(`0ba54b0c4`), repaired the three findings of the third audit and added its report (`503f9d0a4`),
and added the fourth report (`4a8633889`), and Claude Opus 5.5 (Anthropic) on the commit of
2026-10-11 that added the first audit report (`6d99f5fcd`). The commits that created the note
(`792a1defd`, 2026-09-01) and revised it on 2026-10-20 (`da017251e`) name no model. A commit
trailer records the commit, not who ran an audit. The assembly scripts that produced this
repository were written with Claude Sonnet 5.5 (Anthropic).

## Files

- Note: [paper/dswh25-prime-power-correction-note.md](paper/dswh25-prime-power-correction-note.md)
  (source), [.pdf](paper/dswh25-prime-power-correction-note.pdf) and
  [.tex](paper/dswh25-prime-power-correction-note.tex) (both generated from the Markdown; see
  Provenance).
- Audit reports (math-skeptic):
  [2026-10-11](paper/skeptic-dswh25-prime-power-correction-note-2026-10-11.md),
  [2026-12-19, first pass](paper/skeptic-dswh25-prime-power-correction-note-2026-12-19.md),
  [2026-12-19, second pass](paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-2.md),
  [2026-12-19, third pass](paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-3.md) and
  [2026-12-19, fourth pass](paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-4.md).
- There is no Lean code in this repository (see "Lean" below).

## The four claims

Copied verbatim from the section "Exact target and status" of the note:

1. The printed middle branch of Theorem 8 in D'orville--Sim--Wong--Ho
   (2025, pp. 11--12) gives
   $S_8(3,8)=5$.
2. Its supporting Lemma 2(2) is false. The pair $a=2$, $b=6$ satisfies all
   hypotheses of that lemma at $p=2$, $i=3$, and $\ell=8$, but
   $\lbrace 2,6\rbrace $ is $8$-sum-free modulo $8$.
3. The correct value is
   $$\boxed{S_8(3,8)=7}.$$
4. More generally, if $p$ is prime, $i\ge1$, and $p\nmid(\ell-1)$, then
   $$\boxed{S_{p^i}(k,\ell)=p^i-1\quad(k\ge i(p-1)).}$$

The note also proves a universal upper bound (Lemma 1.1, S_m(k,ℓ) ≤ m − 1 for every m ≥ 2) that
closes both corrected results. Every mathematical argument of the note is on paper; no SAT
calculation is used as a proof. The note does not present the replacement theorem as a complete
formula for the lower-colour range k < i(p − 1).

## Labels

Each claim carries one label of the project's labelling convention. "Audited" means the
adversarial audits described below, and "CERTIFIED" has the scope stated under "Audit status".

| Claim | Label |
|---|---|
| Claim 1: the printed middle branch of Theorem 8 gives S₈(3,8) = 5 | PROVEN (pen-and-paper), audited, CERTIFIED. The transcription (2.1) of Theorem 8 in §2 of the note is a statement about the source; the audits checked it against the archived journal PDF (not published here) |
| Claim 2: Lemma 2(2) is false; the pair {2,6} satisfies its hypotheses at (p,i,ℓ) = (2,3,8) and is 8-sum-free modulo 8 | PROVEN (pen-and-paper), audited, CERTIFIED. The transcription of the hypotheses of Lemma 2(2) in §4.1 of the note was checked against the same PDF |
| Claim 3: S₈(3,8) = 7 | PROVEN (pen-and-paper), audited, CERTIFIED |
| Claim 4: S_{p^i}(k,ℓ) = p^i − 1 for p prime, i ≥ 1, p ∤ (ℓ − 1) and k ≥ i(p − 1) | PROVEN (pen-and-paper), audited, CERTIFIED |
| Lemma 1.1, the universal cap S_m(k,ℓ) ≤ m − 1, as proved in §1 of the note | PROVEN (pen-and-paper), audited, CERTIFIED |
| Lemma 1.1 in the form "no k-partition of [1,N] with N ≥ m is ℓ-sum-free modulo m": `ModularSchur.no_valid_partition_of_ge_m`, with the consequence `ModularSchur.schurMod_is_greatest`, in `lean/ModularSchur/IntegerBridge.lean` of [mysticflounder/modular-schur](https://github.com/mysticflounder/modular-schur) | PROVEN (Lean), core axioms only: `propext`, `Classical.choice`, `Quot.sound`. Measured on 2026-12-19 by `#print axioms` in the first and in the third audit pass, without a `lake build`: the third pass used compiled files dated 2026-12-17, newer than the source file, and compared the source file with a local checkout of the public repository, not with the live remote. The second pass did not measure the axioms |
| The finite computations of the audits: S₈(3,8) = 7 and neighbouring S₈ values by exhaustive search; the classes C_{j,r} are ℓ-sum-free for the prime powers and ℓ listed below | EMPIRICALLY VERIFIED, on exactly the scopes listed below |

## Audit status

- Five audit passes by model agents, on versions of the note: 2026-10-11, and four on
  2026-12-19. The second pass of that date is a fresh pass that read the note before it read the
  first report, the third is a fresh pass that read the note before it read any earlier report,
  and the fourth is a scoped re-audit of one diff.
- Verdicts: the first four passes are NEEDS WORK. The fourth pass of 2026-12-19 is CERTIFIED for
  the text with SHA-256 `1679b1ad5c525d5816699ce6da259a4955dd5a62b6faf99cdf5a71cb0c53e0c6`, which is the note published here before the notation
  rewrites. Its scope is the diff between the text that the third pass audited (`0ba54b0c4`) and
  this text (`503f9d0a4`): four edits to Sections 8 and 10. The lines that the diff leaves
  unchanged rest on the third pass, which read the whole note, found no mathematical error and
  found three blocking findings, all wording in Section 8 (the diff repairs all three). The
  fourth pass did not re-check the mathematics of claims 1–4, the Lean declarations, reference
  [1] or the numerical statements of Theorems 9 and 10; those rest on the third pass.
- CERTIFIED is the verdict of a model agent under the project's audit convention (every finding
  of the report is OK; strengthening candidates and unchecked bibliographic identifiers do not
  block). It is not a refereeing decision.
- None of the five passes found an error in the proofs of claims 1–4. The 2026-10-11 pass found
  one remark of §7.1 that was false as written (its finding F9: the hypothesis ℓ ≥ p^i − 1 was
  missing and "elements" stood for "pairs"). The note was corrected on 2026-10-20, and the first
  pass of 2026-12-19 checked the correction.
- The 2026-10-11 verdict concerned secondary statements: a Lean claim without a declaration
  name, the labels of the completion matrix, the word "recoverable" in rows of the downstream
  table, and an unstated step of Lemma 1.1. The verdicts of the first two passes of 2026-12-19
  concerned wording and the coverage of the downstream table (§8 of the note) and of the
  completion matrix (§10). The third pass concerned three wording points of §8: the section
  named for a quotation of the 2025 paper, the scope sentence of the downstream table, and the
  sorting of its entries into proved facts and dependency checks. The note was revised after
  each report.
- The reports pin versions of the note (see Provenance). The first two pin versions that match no
  committed version, the third pins the committed version `0ba54b0c4`, and the fourth pins the
  published text. Their line numbers and quotations refer to the audited versions.

## Scope of the finite computations

All of these were run by the auditors, with their own code; the scripts were deleted after each
audit, so the reports are the record. None of them proves a general statement.

- S₈(3,8) = 7 and neighbours:
  - second 2026-12-19 report, (b): all 3^N colourings of [1,N] with a multiset-based safety test
    for N = 1,…,9; valid colourings into at most 3 classes exist for N ≤ 7 and none for N = 8, 9;
    the only valid partition of [1,7] up to colour names is {1,3,5,7}, {2,6}, {4};
  - first 2026-12-19 report, (a): exact S₈(k,ℓ) for k = 1,…,7 and ℓ = 8, 10,…, 20 is
    1, 3, 7, 7, 7, 7, 7 for every ℓ, against the printed values 1, 3, 5, 7, 7, 7, 7; the only
    mismatch is k = 3;
  - 2026-10-11 report: exhaustive backtracking gives S₈(3,8) = S₈(4,8) = 7;
  - third 2026-12-19 report: exhaustive search gives S₈(3,8) = 7, with valid partitions for
    exactly N = 0,…,7; at (p,i,ℓ) = (2,3,8) the pair {2,6} is the only 8-sum-free pair among the
    elements that the source's hypotheses admit;
  - fourth 2026-12-19 report: S₄(k,ℓ) = 1, 3, 3, 3 for k = 1,…,4 and even ℓ = 2,…,14; {2,6} is
    the only safe pair in {2,4,6,8} at modulus 8; S₈(4,8) = 7.
- The classes C_{j,r} of §6 are ℓ-sum-free modulo q = p^i:
  - first 2026-12-19 report, (b): all 44 prime powers q ≤ 128 and every ℓ with 2 ≤ ℓ ≤ 3q and
    p ∤ (ℓ − 1): 6495 instances, no failure, with two independent sumset implementations in
    agreement; negative control: in each of the 688 instances with p | (ℓ − 1) at least one class
    fails;
  - second 2026-12-19 report, (f): all 27 prime powers q ≤ 64, the same range of ℓ: 1893
    instances, no failure; negative control: 285 of 285 instances with p | (ℓ − 1) have failing
    classes; spot checks at q = 81, 125, 128, 243, 343 with ℓ from q − 1 to q + 3;
  - 2026-10-11 report, (A) and (B): every prime power q ≤ 512 (117 moduli), 2 ≤ ℓ ≤ 3q, p ∤ (ℓ − 1):
    73,611 pairs, every class ℓ-sum-free; negative control: at least one class fails in each of
    the 2,502 pairs with p | (ℓ − 1); and a SAT check at k = i(p − 1) for 12 moduli and 212
    pairs (q,ℓ), in which [1,q − 1] is satisfiable with a validated model and [1,q] is
    unsatisfiable with a DRAT-checked proof.
- Counterexamples to the printed middle branch beyond p = 2: third 2026-12-19 report, S2: for
  all 22 pairs (p,i) with p ≤ 13, i ≥ 3 and p^i ≤ 5000, the printed value at k = i(p − 1)
  differs from p^i − 1 (for example (3,3,6): 14 against 26; (5,3,12): 44 against 124); for i ≤ 2
  the two agree.

## What is not claimed

- A complete prime-power formula for k < i(p − 1). This range is open (§7.2 of the note).
- That the threshold k = i(p − 1) is sharp. The 2026-10-11 report records that it is not sharp for
  small ℓ.
- The numerical statements of Theorems 9 and 10 of the 2025 paper are not re-derived in the note.
  (The 2026-10-11 report compared the printed values with exhaustive values for m = 5 and m = 7
  on 280 cells without a mismatch; that comparison is not a claim of the note.)
- The entries "not affected", "remains valid" and "can be repaired" in the downstream table (§8)
  are dependency checks against the source text, not independent verifications of every line of
  the 2025 paper. The entries that assert a proved fact are listed in §8 of the note.
- The identifiers of reference [1] (Chappelon, Revuelta Marchena and Sanz Domínguez, "Modular
  Schur numbers", *Electron. J. Combin.* 20(2) (2013), #P61): the third pass checked the DOI
  10.37236/2374 against Crossref and the arXiv number 1306.5635 against the arXiv abstract page.
  Neither page refers to the other, so the pairing of the arXiv and journal versions rests on the
  same title, authors and abstract.
- A Lean proof of the correction. Only the universal cap is in Lean. Theorem 5.1, Theorem 6.1
  and Corollary 6.2 are pen-and-paper results.
- The infinite family of §6.2 that contradicts the printed middle branch is proved for p = 2 only.
  The third pass checked the disagreement for 22 pairs (p,i) with i ≥ 3 (see the finite
  computations above); that is a finite computation, not a proof, and it is not in the note.

## Lean

The Lean declarations named above are not copied into this repository. They are in
[mysticflounder/modular-schur](https://github.com/mysticflounder/modular-schur), in the file
`lean/ModularSchur/IntegerBridge.lean`. The first 2026-12-19 report compared that public file
with the project's working copy and found them byte-identical.

## Paths in the audit reports

The audit reports and the note name files of the private source project. In this repository:

| Path in the reports | Here |
|---|---|
| `docs/paper/dswh25-prime-power-correction-note-draft.md` and `.pdf` | `paper/dswh25-prime-power-correction-note.md` and `.pdf` (a later version of the note for the first two reports; see Provenance) |
| `docs/skeptic-dswh25-prime-power-correction-note-2026-10-11.md`, `…-2026-12-19.md`, `…-2026-12-19-2.md`, `…-2026-12-19-3.md`, `…-2026-12-19-4.md` | the five reports in `paper/` |
| `lean/ModularSchur/…` | files of [mysticflounder/modular-schur](https://github.com/mysticflounder/modular-schur) |
| `public/…` (checkouts of public repositories inside the source project) | the public repositories themselves, including this one |
| `docs/references/…` (the archived journal PDFs of the 2025 paper and of Chappelon et al., their notes, the reference registry), `docs/phase2-S8-table.md`, `scripts/publish-public.sh`, `scripts/check-public-release.sh`, `scripts/public-lean-modules.txt` | project-internal, not published here |

## Provenance

This repository is assembled from a private working repository. The files below were copied on 2026-12-21 (UTC) from the source project's working copies.
The licence is byte-identical. The note differs from the working copy in one sentence of
§9 (the project-internal file that records the SAT run is named in the working copy and is
described here as a project-internal record that is not published) and in the notation of
its formulas: GitHub's Markdown drops the backslash of an escaped brace and one backslash
of some line breaks, so `\{ \}` is written with the macros `\lbrace` and `\rbrace`, and two
line breaks lose their optional `[3pt]` spacing or a following space. The five audit
reports differ from the working copies where they named private paths or tools (a local
solver path, a local scratch directory, project-internal index commands), which are
replaced by generic wording, and in the same brace notation; no finding, verdict or label
is changed. Every rewrite is asserted to match an exact number of times.

The `.tex` and `.pdf` are generated from the Markdown note with the sentence rewrite only,
before the notation rewrites (pandoc 3.14, pdfTeX 3.141592653-2.6-1.40.29 (TeX Live 2026)), with the pandoc
defaults (`pandoc note.md --standalone`, then two pdfLaTeX passes), with
`SOURCE_DATE_EPOCH` set to 2026-12-19T00:00:00Z and `FORCE_SOURCE_DATE=1`. The assembly
builds them twice in separate directories and requires identical bytes. The pdfLaTeX log
has no "Missing character", "Undefined control sequence" or "LaTeX Error". It has one
overfull box wider than 5pt (13.4pt): the unbreakable name
`mysticflounder/modular-schur` in the sentence of §9 on the Lean proof; the note text and the
pandoc defaults are not changed, so the line runs into the right margin.

SHA-256 values of the note:

- Working copy in the source project, and the version published here before the
  rewrites: `1679b1ad5c525d5816699ce6da259a4955dd5a62b6faf99cdf5a71cb0c53e0c6` (663 lines), the committed version
  `503f9d0a4`. It differs from the committed version of 2026-12-19
  (`d3a875371`, SHA-256 `c2563d04b6e4d3960da2104d32c8930183b38dab3e558f75c75f17850d39919c`) in the date line (the
  word "draft" was removed, `0ba54b0c4`) and in four edits to Sections 8 and 10 that
  repair the three findings of the third report (`503f9d0a4`). The intermediate committed
  version `0ba54b0c4` has SHA-256 `2636eeea77e7c6987f05693c18c70cdc83e631fd71a5a28fd615ec846a063669`. Two earlier committed
  versions have SHA-256 `cde4a9606f8cb7ccc74f6549c74663c40bd2dca0b09d60ee74896452821c5781` (2026-09-01, `792a1defd`)
  and `7ef8d4e0556e739df34e4a92cacb733840c6149b376d285de30d934a302be288` (2026-10-20, `da017251e`).
- The first 2026-12-19 report pins the audited version `f6eb200e5e6b686cd6d6f2aa0b0ce9f5ea11d0a587feb53f3a01145c775811c7`, and the
  second pins `7b85ee991ad88f4780d8005d12c52528b5b1c499937b44b6f84d2cfbefb76839` (651 lines). Neither is a committed version
  of the note in the source project's history (checked against the committed
  versions above), and neither equals the note published here (663 lines). The
  third report pins `2636eeea77e7c6987f05693c18c70cdc83e631fd71a5a28fd615ec846a063669`, the committed version `0ba54b0c4`. The fourth
  report pins `1679b1ad5c525d5816699ce6da259a4955dd5a62b6faf99cdf5a71cb0c53e0c6`, the note published here before the rewrites. The line
  numbers (`:NNN`) and the quotations of the reports refer to the audited versions,
  not to the copy in `paper/`. The 2026-10-11 report pins no SHA-256 of the note.

| File | Copy | SHA-256 of the source (first 16 hex digits) | SHA-256 of the file here (first 16) |
|---|---|---|---|
| `LICENSE` | identical | `b40930bbcf80744c…` | `b40930bbcf80744c…` |
| `paper/dswh25-prime-power-correction-note.md` | one sentence and the math notation rewritten | `1679b1ad5c525d58…` | `51b1021fb8f7a686…` |
| `paper/skeptic-dswh25-prime-power-correction-note-2026-10-11.md` | private names and math notation rewritten | `a7d27bdf720b95f0…` | `c5c1f9f93f9670d4…` |
| `paper/skeptic-dswh25-prime-power-correction-note-2026-12-19.md` | private names and math notation rewritten | `ffedfa9a7054ada0…` | `95cda2092fcae948…` |
| `paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-2.md` | private names and math notation rewritten | `41a2aa8f2497ed64…` | `4127abd3c42966df…` |
| `paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-3.md` | private names and math notation rewritten | `32d1288addfcb999…` | `7d54ebad09a86b4c…` |
| `paper/skeptic-dswh25-prime-power-correction-note-2026-12-19-4.md` | private names and math notation rewritten | `4d02725884449a76…` | `71bfd7518f84c569…` |
| `paper/dswh25-prime-power-correction-note.tex` | generated from the note | — | `3a7fbf26894d72a9…` |
| `paper/dswh25-prime-power-correction-note.pdf` | generated from the note | — | `0c4e7f22ad8a86d7…` |

## Citation and archive

Archive: Zenodo, DOI [10.5281/zenodo.25440463](https://doi.org/10.5281/zenodo.25440463) (all
versions). Version 1.0.0 (release `v1.0.0`):
[10.5281/zenodo.25440464](https://doi.org/10.5281/zenodo.25440464). The archived `v1.0.0`
snapshot predates these DOI lines; apart from the README and `CITATION.cff` it holds the same
files. `CITATION.cff` gives the DOI of all versions. `.zenodo.json` holds the Zenodo metadata of
a release (resource type Preprint); Zenodo uses it instead of `CITATION.cff` for the archive
record, and `CITATION.cff` serves the citation box of this repository.

## License

Apache-2.0, see [LICENSE](LICENSE).
