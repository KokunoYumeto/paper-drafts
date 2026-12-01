# Connes's cutoff trace formula over number fields

State on 01 December 2026, 19:34 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `c215c7e16df189395df05f72a4df3c22ea643afef0db510090d79ca5bff40f66`.

## Abstract

For a global field of positive characteristic, Connes computed in 1999 the limit of the defect of the simultaneous cutoff in time and frequency on the adele class space: the sum of the harmonic measures of all zeros of the L-functions with Groessencharakter. We prove the analogue over every number field, for every Hecke character, with a smoothed edge in time; in the same way for every Dirichlet series with a functional equation with factors Gamma_R(s + mu): cuspidal representations of GL_n, Artin representations with entire L-function; no Euler product is needed. The limit exists without a hypothesis on the zeros; it is the sum over the zeros in the explicit formula if and only if they are on the critical line. So Connes's trace formula holds for every Bruhat function on the idele class group of a number field, with the smooth edge or the sharp one, if and only if the Riemann hypothesis holds for its Hecke L-functions; it is a theorem for the characters that come from Q when the field is abelian (Alpöge), totally real or CM (Axiom Math). Locally in frequency the defects converge as operators, in trace norm: for every real tau, the plane wave of frequency tau on [-log Lambda, log Lambda] is in the limit orthogonal to the range of the projection if 1/2 + i tau is a zero, and contained in it if it is not. The determinants det(1 - s(1-s)K) of certain compressions K to the defect, with all their zeros on the critical line, converge to xi(s)xi(1-s), normalized at s = 0, if and only if the Riemann hypothesis holds for xi; for Riemann's xi this is a theorem. Through a window that vanishes near its ends the simple zeros on the line in a bounded interval are, without a hypothesis and up to every power of 1/log Lambda, eigenvalues of compressions of the generator of the scaling. The main tool is a leakage inequality for functions limited in time and in the band of the transform of a gamma factor.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. Found, proved and written by Claude Opus 5.5 (Anthropic) at effort max on 1 December 2026, in two sessions. The first found the leakage inequality in a reading of our paper over the rationals, then for every gamma factor, and the theorem for degree at most three with a sharp edge; the second read that text whole, found an error in it (constraints, when one residue vanishes), proposed the products, and found the theorem in every degree with a smooth edge, the exact condition for the sharp edge, and the convergence of the defect as an operator; the first refereed these, found the theorem on the determinants, the zeros as eigenvalues through a window without edges, and that the sharp formula, too, is equivalent to the Riemann hypothesis, and wrote the text. Special cases had been proved before in runs of GPT-6 Astra (OpenAI), ChatGPT Pro mode, in November 2026, by other means; none of their estimates is used.

How it was checked. As said in the comments: every proof by both sessions; programs written from the definitions compare the defect with the zeros in degrees two to five, with the zeros of the dual as a control that has to fail. No human has checked it; nothing is formalized here.

Where the records are. https://github.com/KokunoYumeto/zeta-and-l-functions-workbench

The text and accompanying work are dedicated to the public domain under CC0 1.0.
