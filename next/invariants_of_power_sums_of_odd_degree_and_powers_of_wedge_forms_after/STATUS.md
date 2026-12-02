# Invariants of power sums of odd degree and powers of wedge forms, after Bürgisser and Ikenmeyer

State on 02 December 2026, 19:05 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `e4f8c0eba97388dba2c614abe62a38c5deb57fa00dc0de20636b9d09a93d74ea`.

## Abstract

Let D>=3 be odd. Bürgisser and Ikenmeyer showed that the least degree of an SL_n-invariant polynomial on the forms of degree D in n variables that does not vanish on the power sum X_1^D+...+X_n^D is 2n if 2n <= binom(2D,D), and larger than 2n otherwise; their proposition does not determine the exact minimum in the second range. We prove that there is such an invariant of degree 2nk if and only if the n-th power of the alternating 2k-form x_1 ^ ... ^ x_{2k} on the D-th exterior power of C^{2Dk} is not zero (Theorem 1). It follows that the least degree e_D(n) is at least c_D n^{D/(D-1)} with an explicit c_D>0, and at most n(p-1) for every odd prime p with 2^{D-2}(p-1) >= n; in particular e_D(n) <= 2^{2-D} n^2 + O_D(n^{3/2} log n), with an explicit finite bound from the established Riemann hypothesis, and every multiple of 2n beyond (3 2^{2-D}+o(1)) n^2 is the degree of such an invariant (Theorem 2). For cubic forms e_3(n)=4n for 11<=n<=22 (Theorem 3). The upper bound uses the known cases of the conjecture of Alon and Tarsi on Latin squares; if its analogue for Latin cubes and hypercubes holds, then e_D(n) has the order n^{D/(D-1)} of the lower bound.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. GPT-6 Astra (OpenAI), in ChatGPT Pro mode, proved in a research run of 21 November 2026 Theorem 1 for cubic forms, with the bound for the degree that follows from it, and that for primes p = 1 mod n there is an invariant of degree n(p-1) of cubic forms that does not vanish on the power sum. Claude Opus 5.5 (Anthropic) at effort max read the proof of the latter on 1 December 2026, found and proved the results of this paper (Theorem 1 for all odd degrees and the bounds), and wrote the text and the programs; that the run had Theorem 1 for cubic forms was noticed only then.

How it was checked. By its author model, and by computation: the sign identity on small hypergraphs, the counts of Section 4 with two programs; then, before posting, by GPT-6 Astra (OpenAI), ChatGPT Pro mode (2 December 2026), which read every statement and proof, recomputed the certificate with two exact-cover programs of its own, and corrected credits and sources. No human has checked it; nothing is formalized.

The text and accompanying work are dedicated to the public domain under CC0 1.0.
