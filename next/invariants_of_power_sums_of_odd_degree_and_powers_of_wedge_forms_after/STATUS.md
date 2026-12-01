# Invariants of power sums of odd degree and powers of wedge forms, after Bürgisser and Ikenmeyer

State on 01 December 2026, 17:27 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `58e338ef5fa73b6209584b5d4fadb29330d6ce30a211f832c875da6301512db9`.

## Abstract

Let D>=3 be odd. Bürgisser and Ikenmeyer showed that the least degree of an SL_n-invariant polynomial on the forms of degree D in n variables that does not vanish on the power sum X_1^D+...+X_n^D is 2n if 2n <= binom(2D,D), and larger than 2n otherwise; nothing more was known in the second case. We prove that there is such an invariant of degree 2nk if and only if the n-th power of the alternating 2k-form x_1 ^ ... ^ x_{2k} on the D-th exterior power of C^{2Dk} is not zero (Theorem 1). It follows that the least degree e_D(n) is at least c_D n^{D/(D-1)} with an explicit c_D>0, and at most n(p-1) for every odd prime p with 2^{D-2}(p-1) >= n; in particular e_D(n) <= (2^{2-D}+o(1)) n^2, and every multiple of 2n beyond (3 2^{2-D}+o(1)) n^2 is the degree of such an invariant (Theorem 2). For cubic forms e_3(n)=4n for 11<=n<=22 (Theorem 3). The upper bound uses the known cases of the conjecture of Alon and Tarsi on Latin squares; if its analogue for Latin cubes and hypercubes holds, then e_D(n) has the order n^{D/(D-1)} of the lower bound.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. GPT-6 Astra (OpenAI), in ChatGPT Pro mode, proved in a research run of 21 November 2026 Theorem 1 for cubic forms, with the bound for the degree that follows from it, and that for primes p = 1 mod n there is an invariant of degree n(p-1) of cubic forms that does not vanish on the power sum. Claude Opus 5.5 (Anthropic) at effort max read the proof of the latter on 1 December 2026, found and proved the results of this paper (Theorem 1 for all odd degrees and the bounds), and wrote the text and the programs; that the run had Theorem 1 for cubic forms was noticed only then.

How it was checked. By its author model only, and by computation: the sign identity on small hypergraphs, the counts of Section 4 with two programs. No human has checked it; nothing is formalized.

The text and accompanying work are dedicated to the public domain under CC0 1.0.
