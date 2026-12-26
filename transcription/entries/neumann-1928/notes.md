# Notes: neumann-1928, "Zur Theorie der Gesellschaftsspiele"

PDF pages 301–326 (printed 295–320), the whole article from its title to "(Eingegangen am
24. 7. 1927.)". File: `source/entries/neumann-1928.ptx`. No macros added to `main.ptx`, no
figures.

## What was done

- Pass 1: read every page image beside `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page image, line by line; every formula
  read from zooms (300 dpi for displays, 600–1200 dpi for subscripts, primes and relation
  signs). Page comments `<!-- page N (PDF M) -->` at every page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan. Formulas set on their own line inside
  footnotes (fn 3, 9, 12, 13, 14, 16, 17) are inline `<m>`, because `fn` takes no `md`;
  each has a comment "set on a line of its own".

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Einleitung (no number) | 1 | neumann-1928-einleitung |
| I. | 2 | neumann-1928-sec-I |
| II. | 3 | neumann-1928-sec-II |
| III. | 4 | neumann-1928-sec-III |
| IV. | 5 | neumann-1928-sec-IV |
| V. | 6 | neumann-1928-sec-V |

The Einleitung had to be a section: a chapter's `introduction` takes neither a `title`
nor `paragraphs` (validation refused both), and the Einleitung has a heading and two
numbered articles. Every reference to a section is an `xref` with the printed words
("Abschnitt 3", "Abschnitte 1.", "Abschnitten II, III", "Abschnittes I", "IV", "IV, 3.",
"V, 1."). The numbered articles inside the sections are `paragraphs` titled with the bare
number, so they print as bold run-in "1." etc. as in the original.

## Judgments for the reviewer to check

- **Blocks without a heading** (standing rule): the italic definition of the game α)–ε)
  (PDF 302–303) and of the "Spielmethode" (PDF 305–306) are `definition`s, property (K)
  (PDF 313) is a `definition` titled "(K)", and the italic statement on PDF 315 ("Wenn
  f(ξ, η) eine stetige Funktion ist, ... so ist Max Min = Min Max") is a `claim`. They print
  as Definition 1–3 and Claim 4, which the original does not. They hold no `<em>`, so the
  definitions print upright where the page is italic. The other italic passages (the
  question on PDF 301, the game descriptions on PDF 302, 307–308, 318, relations 1.–5. on
  PDF 311, the summary on PDF 323, the conditions on PDF 324–325) stay italic prose (`em`).
- **Section IV has no printed "1."**: the text calls its opening part "1." (PDF 318 "in 2.",
  PDF 321 "in 1. erkannten"). The opening paragraphs are plain paragraphs of the section,
  and the first has xml:id neumann-1928-IV-1, which the "1." reference targets.
- **Coalition subscripts on PDF 324–326**: M_{(…)} with small brackets that have a bump in
  the middle at 1200 dpi; read as braces `\{ \}` (they are sets of players). If they are
  parentheses, change `\{`/`\}` in section V and fn 16, 17 throughout.
- **Repeated footnote mark 14)** (PDF 323): printed after the display for M (n = 2) and after
  the display for M_{2,3}. The note is about the Max and Min of both. It hangs on the first
  mark, and the second is recorded in a comment.
- **Footnote marks on displays** (fn 9 on PDF 312, fn 12 on PDF 319, fn 13 on PDF 322, fn 14
  on PDF 323): PreTeXt allows no `fn` inside `md`, so each follows its display, with a comment.
- "(Fortsetzung der Fußnote 17 auf nächster Seite.)" (PDF 325) is a printer's line and is
  left out, with a comment. Footnotes 9, 10 and 17 have paragraph breaks, kept as comments.

## Uncertain readings that change the mathematics (please check on the scan)

1. **PDF 311, II.3, range of Max_ξ and Min_η** (faint page): "ξ_1 ≧ 0, …, ξ_{Σ_1} ≧ 0,
   ξ_1 + … + ξ_{Σ_2} = 1, Min_η … η_1 ≧ 0, …, ξ_{Σ_2} ≧ 0, η_1 + … + η_{Σ_1} = 1". The
   second-order subscripts are a vertical stroke (1) or a hook (2) at 1200 dpi, and I
   transcribed them as they look: 1, 2 in the first line and 2, 1 in the second. The ξ in the
   middle of the η line is clearly ξ (a misprint, kept). The sense wants Σ_1 throughout the
   first line and Σ_2 and η throughout the second.
2. **PDF 314, III.2, "hebt M^{ξ_r} bzw. M^{η_s} die Abhängigkeit"**: the subscript of η is
   tiny and looks more like r than s. Transcribed η_s (as in the line before and in α)),
   with a comment.
3. **PDF 320, IV.2, "ξ'_{pq} = η̄'''_q η̄''_q, ξ''_{pr} = η̄'''_r η̄'_r, ξ'''_{qr} = η̄''_q η̄'_r"**: the
   subscripts of the first factor in the first two equations run into the descender of η.
   I read q and r. The sum after them wants η̄'''_p in both.
4. **PDF 320, the sum after it**: last term transcribed "g_1(pqr) η̄'_r η̄''_p η̄'''_q". The sense
   wants η̄''_q η̄'''_p. The p/q of these subscripts are close to the limit of the scan.
5. **PDF 324, V.2, the line for M'_{1,3}**: its label looks like M'_{2,3} (the first digit
   curved like 2, unlike the straight 1 of M'_{1,2} above). Transcribed M'_{2,3}, so lines 2
   and 3 now carry the same label, with an "As printed" comment.
6. **PDF 325, fn 17, Σ_{p in 𝔐} v_p**: the letter after "in" is a blot at this size. It is
   read as 𝔐 because 𝔐 is the subset of the formula. It could also be 𝔊 (the OCR read "@").

## What looks wrong in the original (kept as printed, with comments)

- PDF 303: in the parenthesis after ε), α_1^{(μ)}, …, α_{M_μ}^{(μ)} has the index μ as superscript, the other way round from γ) (α_μ^{(1)}). PDF 304 repeats it.
- PDF 305 and 306: capital Z ("Es ist Z = 1", "μ = 1, 2, …, Z") where the definition writes z.
- PDF 306: ν_2^{(m,k)} has no bar, unlike ν̄_1^{(m,k)} and ν̄_{β_{m,k}}^{(m,k)}.
- PDF 307: 𝔖_{u_n}^{(1)}, where (n) is meant; "Aus f_1 + f_1 + … + f_n ≡ 0".
- PDF 308: "hängt nur nur von x_m ab" (nur at the end of one line and the start of the next).
- PDF 309: the Morra table prints g(3, 3) twice (the middle entry would be g(3, 2)).
- PDF 312, fn 9: "Sur les systèmes de formes linéares" (for linéaires), zoomed and confirmed.
- PDF 313/314: exponents ξ_p, η_q in "M^{ξ_1} … M^{ξ_p} M^{η_1} … M^{η_q} f", where M, N would be expected.
- PDF 314: f^*(ξ_1, …, ξ_{r−1}, η, …, η_s), the first η with no subscript.
- PDF 315: "…." (a point for the comma) after the dots in two formulas; "f^*(ξ_1, …, ξ_r, η'_1, …)" with a star and ξ_r.
- PDF 316: "K''(ξ  )" with the star missing (a blank where it stood); fn 10: "f(ξ, η) ≦ Min_η f(ξ, η) − δ" and "f(ζ, η) ≦ Min_η f(ζ, η) − ½δ" (≦ zoomed, clearly printed), and "K(ζ) ≧ K(ξ) − ε" without primes.
- PDF 317: "sowohl … also auch" (for "als auch").
- PDF 319: no closing parenthesis in "(g_1(pqr) + g_2(pqr) ξ_{pq} η_r" (second line of the chain).
- PDF 324: η_{p_{ν_1}, …, ν_{n−k}} (the last index lacks its p) in the display; η_{ν_1, …, ν_{n−k}} (no p at all) in the range text after it.
- Notation varies between sections. The text says "Spielmethoden 𝔖", and the item list on PDF 306 has 𝔖̄ with a bar, kept.

## Faint or broken marks kept at their sensible reading (comment in the file, not questions)

PDF 304 broken closing quote after "Resultat"; PDF 304 fn 4 "Erwartungswert" (OCR "Eıwartungswert"), fn 6 "ein" (OCR "eis"); PDF 311 first display, the subscript of the second Min faint (read η); PDF 313 η_q damaged in the first sum, two dots for an ellipsis in the big display; PDF 314 a speck over "Maximalwerten"; PDF 316 fn 10 a speck after "muß"; PDF 320 the three primes of the last factor of the first term broken (looks like "ν"), the g of g_2 damaged; PDF 323 "Parue" for "Partie" (t, i broken), trailing comma under the third sum; PDF 325 "elementfremde", "sind" damaged, fn 16 "u = 3" for n = 3; PDF 319 fn 12 "S_2" (small, read as 2).

## Conventions to add

- **Identity sign**: the volume's ≡ (three bars, "gilt identisch") is `\equiv`. Zoomed and distinct from = on PDF 303, 307, 308.
- **Old not-equal "=|="** (an equals sign crossed by a vertical stroke, PDF 310, 316): `\neq`.
- **Max / Min with subscript**: `\operatorname{Max}_\xi`; with a range stacked under it, `\mathop{\operatorname{Max}_{\xi_1}}\limits_{\substack{…}}`.
- **ϱ**: the looped rho of PDF 324 is `\varrho`.
- **Percent "⁰/₀"** (PDF 304, fn 5): written %.
- **An unnumbered Einleitung followed by Roman sections** becomes a section of its own (an `introduction` takes no title and no `paragraphs`); the Roman sections are renumbered 2, 3, ….

## Settled by zooming (no action)

- Fractions ⅙ D and ⅓ D in IV.3 β) (PDF 322) and in the summary (PDF 323): denominators 6 and 3.
- α (not a) in α_{pq} (PDF 313): open bowl with horns.
- v (not ν) in Σ_{v=1}^{M} β_v and "die Zahl v" (PDF 307): rounded bottom.
