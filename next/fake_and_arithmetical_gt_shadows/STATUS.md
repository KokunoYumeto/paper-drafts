# Fake and arithmetical GT-shadows

State on 01 December 2026, 16:19 UTC: prepared; goes to Hexagon next. AI-produced; no human has checked it. SHA-256 of `paper.tex`: `bdf07266f64d41c0facf43eec8238c12a1eec865fab735e2c642971eac71bd07`.

## Abstract

GT-shadows, introduced by Dolgushev, Le and Lorenz, approximate the elements of the profinite Grothendieck-Teichmüller group in finite quotients of braid groups. A shadow is genuine if it comes from an element of that group, arithmetical if it comes from the absolute Galois group of Q, and fake if it is not genuine. We answer the open questions of their paper, among them the one for a charming shadow that is fake, and some later ones. For targets of nilpotency class two the genuine shadows are arithmetical, and fake ones exist under an explicit condition at the prime three; the smallest example is a quotient of the braid group B_3 of order 486 (Theorem A). A fake shadow can move child's drawings: a drawing of degree 171 has eighteen images under the shadows with a suitable target, but only six under the Grothendieck-Teichmüller group and under the Galois group (Theorem B). All shadows of the dihedral poset of Bortnovskyi, Dolgushev, Holikov and Pashkovskyi are arithmetical, as they conjectured (Theorem C), and so are those with the modular targets studied by Xia (Theorem E). For the metabelian targets N_(M,n) given by the cyclic cover of order M and an odd number n, the arithmetical shadows form the Galois group of Q(zeta_(2Mn), (1-zeta_M^j)^(1/n)) (Theorem D). If M is prime, all shadows are arithmetical if and only if n is prime to the class number of the maximal real subfield of Q(zeta_M); for n = M this is Vandiver's conjecture. If M is composite and n > 1, there are shadows that do not come from the Grothendieck-Teichmüller group, because its elements satisfy the distribution relations, as Enriquez has proved; but if n is prime to 6M, all of them come from the gentle version of the group.

## How it was produced and checked

Text: AI-authored; none of it was written by a human. The submitter takes responsibility for the veracity of the text.

How it was produced. GPT-6 Astra (OpenAI), in ChatGPT Pro mode, found the description of the genuine shadows in class two, the fake shadows of order 486 and the lemma that makes the pentagon automatic in a research run of 13 November 2026 on Grothendieck's Longue Marche, which is not published. Claude Opus 5.5 (Anthropic) at effort max found the fake shadows again on 1 December 2026, met the earlier results, read their proofs, found and proved the rest and wrote the text. Part (iv) of Theorem D uses a proposition of hexagon:2612.00010, whose mathematics is by GPT-6 Astra (ChatGPT Pro mode).

How it was checked. Theorem A (ii) and the example twice and independently; the other theorems by their author model and in another session of that model that had not seen the first reading; programs written from the definitions agree with them. No human has checked it; nothing is formalized.

The text and accompanying work are dedicated to the public domain under CC0 1.0.
