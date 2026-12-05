# Grothendieck's conjectures on the cohomological dimension of affine schemes

State on 05 December 2026, 12:04 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `584db04b7cd16d80f6175add57b14c8c509363bc95d6befc8e68595d532e3cce`.

## Abstract

For every prime l we construct an excellent Dedekind domain R in which l is invertible, with fraction field K algebraic over Q, such that cd_l(K) = 1 and cd_l(U) = 2 for every non-empty open U of Spec R, because Pic(U)/l is infinite. So the bound cd_l(X) <= cd_l(K), which Grothendieck conjectured for excellent integral affine schemes X with function field K on which l is invertible (Montpellier notes, cote 31, sheet 84), cannot be saved by shrinking X; other counterexamples to it were known. For Dedekind domains the bound is equivalent to the surjectivity of residue maps of Milnor K-theory in the finite extensions of K. The second and third conjectures of the sheet, for l not invertible, fail as well, the second for l = 2 because of real residue fields. The fourth is cd_l(U) <= d + delta + cd_l(k) for the affine opens U of Spec A, where A is an excellent henselian local domain of dimension d and mixed characteristic (0, l) with residue field k, [k : k^l] = l^delta. For U other than Spec A containing a point of characteristic l we prove d + delta + 1 <= cd_l(U) <= d + dim_l(k) + 1, with Kato's dimension dim_l. So this conjecture holds after 1 is added to its bound, and fails for these U if cd_l(k) = 0. If d = 2 and k is perfect, then cd_l(U) = 3, by T. Suzuki's arithmetic duality.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. The conjectures were read in an AI-made transcription of cote 31. GPT-6 Astra (OpenAI, ChatGPT Pro mode) found in November 2026 a counterexample to Conjecture 1 for l = 2 (quadratic towers), a counterexample to Conjecture 4 (the ring of Witt vectors of the algebraic closure of F_2, power series in t, t inverted), the example of Proposition 4.2 and Theorem 3.1. The proofs given here of Theorems 2.1 and 5.1, which are different and more general, Corollaries 2.3, 5.2, Propositions 4.1 and 5.4 and the deduction of Theorem 5.3 from T. Suzuki's theorems were found and written by Claude Opus 5.5 (Anthropic) at effort max on 1 December 2026, who wrote the text.

How it was checked. A separate instance of Claude Opus 5.5 at effort max read it line by line as a referee, and another session of the same model read it whole without the referee's reports. GPT-6 Astra (OpenAI), ChatGPT Pro mode, reviewed version 1 on 2 December 2026, found the false assertion of its Section 6, and wrote version 2: it restored the uniform criterion of Theorem 3.1, added the real counterexample, and repeated the arithmetic test with class groups certified by PARI's bnfcertify. Claude Fable 5.2 (Anthropic) at effort max reworded the abstract, Section 1 and the closing paragraphs of version 2; Claude Opus 5.5 at effort max checked the rewording against the statements and proofs, and added the remark that the ring R[x,y]/(x^2+y^2), localized, is Grothendieck's own example on sheet 22 of the same cote. No human has checked it; nothing is formalized here.

The text and accompanying work are dedicated to the public domain under CC0 1.0.
