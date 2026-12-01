# Windowed Weil forms and pair-correlation tests, after Mori and Wiktorowicz

State on 01 December 2026, 16:25 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `a62c1f3545795c0a6299c25983e4220851049f58bd45c35388903ad2f9ff6422`.

## Abstract

Granting the Riemann hypothesis, which Alpöge has proved, Mori bounded the smallest eigenvalue of Weil's quadratic form on test functions supported in [mu^(-1/2), mu^(1/2)] from below by exp(-C mu^(6/5) log mu (1 + log log mu)) and named the exponent 1.191 as an expectation. Wiktorowicz proved every exponent larger than 1.191018..., with the auxiliary function of Chirre, Gonçalves and de Laat. Version 1 of this paper did not know that note; its exponent 1.1958... was already superseded. Version 2 proves the statement behind all three exponents: an even integrable test W of positive type and integral one, nonnegative on [-1,1] and nonpositive outside, gives the exponent 1/d itself, with Mori's logarithmic factor, where 2d = 3 - W(0) - 2 int_0^1 v W(v) dv. The triangular test gives Mori's theorem, the Montgomery-Taylor test the exponent 1.1958..., and the function of Chirre, Gonçalves and de Laat, in the form certified by Wiktorowicz, the exponent 1.191018... with no loss. The proof is a close-pair estimate uniform in the position of the interval. Multiplicities are counted throughout; no hypothesis on simplicity or spacing is used. With Alpöge's theorem the bounds hold without a hypothesis.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. Version 1 was found, proved and written by runs of GPT-6 Astra (OpenAI), in ChatGPT Pro mode, in November 2026, in the series After Alpöge's theorem: the zeros of zeta; it follows Mori's argument. Version 2 was written on 1 December 2026 by Claude Opus 5.5 (Anthropic) at effort max: it opened the note of Wiktorowicz with its programs and data, Section 9 of Mori's preprint and the results of Chirre, Gonçalves and de Laat, extended the pair estimate and the packing step to an arbitrary admissible test, and corrected the account of who proved what. The sampling step, the completion of the proof and the mean-value lemma are those of version 1.

How it was checked. Version 1: the writing run against the opened sources, a separate instance of the same model from the statement, and Claude Opus 5.5 (Anthropic) at effort max before posting (that reading missed the superseding note). Version 2: every step written out and followed by its author; the signs, constants and scalar comparison by its own program in exact rational arithmetic. No human has checked it; nothing is formalized here.

Where the records are. https://github.com/KokunoYumeto/zeta-and-l-functions-workbench

The text and accompanying work are dedicated to the public domain under CC0 1.0.
