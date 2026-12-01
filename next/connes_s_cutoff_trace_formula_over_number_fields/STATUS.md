# Connes's cutoff trace formula over number fields

State on 01 December 2026, 16:37 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `90cdffa54615bc1bcf34a1cdd53f136312afd88e4a51a7460a84778d05726220`.

## Abstract

For a global field of positive characteristic, Connes computed in 1999 the limit of the defect of the simultaneous cutoff in time and frequency on the adele class space: it is the sum of the harmonic measures of all zeros of the L-functions with Groessencharakter. We prove the analogue over every number field, for every Hecke character, with the edge of the cutoff in time smoothed at a scale which tends to zero. In the same way we prove it for every Dirichlet series which has a functional equation with a product of factors Gamma_R(s + mu): for cuspidal automorphic representations of GL_n over number fields, for Artin representations with entire L-function, with or without an Euler product. The limit exists without a hypothesis on the zeros, and it is the sum over the zeros in the explicit formula if and only if they are on the critical line. So Connes's trace formula holds for every Bruhat function on the idele class group of a number field if and only if the Riemann hypothesis holds for its Hecke L-functions; for abelian fields and the characters that come from Q it is a theorem, by Alpöge's. With a sharp edge the same is true in degree at most three, and in higher degree if the mean square on the critical line over [T,2T] is O(T^(2-eta)) for some eta > 0, for example for the Dedekind zeta function of every quartic field. The proof uses an inequality for the functions limited in time and in the band of the transform of a gamma factor: the mass that the band extension of a selected function has outside the window is at most a constant times its mass inside, weighted by any power of the distance to the origin.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. Found, proved and written by Claude Opus 5.5 (Anthropic) at effort max on 1 December 2026, in two sessions. The first found the leakage inequality in a reading of our paper over the rationals, then for every gamma factor, and the theorem for degree at most three with a sharp edge; the second read that text whole, found an error in it (constraints, when one residue vanishes), proposed the products, and found the theorem in every degree with a smooth edge; the first refereed this and wrote the present text. Special cases had been proved before in runs of GPT-6 Astra (OpenAI), ChatGPT Pro mode, in November 2026, by other means; none of their estimates is used.

How it was checked. As said in the comments: every proof by both sessions, the theorem in every degree by the session that had not found it; programs written from the definitions compare the defect with the zeros in degrees two to five, with the zeros of the dual as a control that has to fail. No human has checked it; nothing is formalized here.

Where the records are. https://github.com/KokunoYumeto/zeta-and-l-functions-workbench

The text and accompanying work are dedicated to the public domain under CC0 1.0.
