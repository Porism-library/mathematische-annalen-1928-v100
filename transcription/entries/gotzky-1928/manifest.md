# Manifest: gotzky-1928

Fritz Götzky, *Über eine zahlentheoretische Anwendung von Modulfunktionen zweier
Veränderlicher*, Math. Ann. 100, printed pages 411–437 (PDF 417–443). The entry starts at the
top of PDF 417 and ends with "(Eingegangen am 8. 11. 1927.)" on PDF 443. Nothing from the
neighbouring entries shares these pages.

## 1. Front matter

- Title as printed (two lines, bold, with a final full stop; the full stop is left out).
- Byline: "Von Fritz Götzky in Bieber." → `<author>Fritz Götzky</author>`, with the printed byline in a comment.
- No abstract, date, or keywords. At the end: "Bieber b. Offenbach, 24. Oktober 1927." and "(Eingegangen am 8. 11. 1927.)", both kept as paragraphs.

## 2. Divisions

| printed | PreTeXt | xml:id | page |
|---|---|---|---|
| (untitled introduction) | `introduction` | — | 411 (PDF 417) |
| § 1. Die Modulgruppe in k(√5). | section 1 | gotzky-1928-sec-1 | 413 (PDF 419) |
| § 2. Der Fundamentalbereich. | section 2 | gotzky-1928-sec-2 | 416 (PDF 422) |
| § 3. Ein Satz über Modulfunktionen des Körpers k(√5). | section 3 | gotzky-1928-sec-3 | 422 (PDF 428) |
| § 4. Thetafunktionen in k(√5). | section 4 | gotzky-1928-sec-4 | 425 (PDF 431) |
| § 5. Abschätzung der Thetafunktionen im Fundamentalbereich. | section 5 | gotzky-1928-sec-5 | 427 (PDF 433) |
| § 6. Einführung neuer Funktionen und deren Transformation. | section 6 | gotzky-1928-sec-6 | 429 (PDF 435) |
| § 7. Schluß des Beweises. | section 7 | gotzky-1928-sec-7 | 434 (PDF 440) |

The section numbers match the printed ones, so nothing is renumbered.

## 3. Numbered items

Theorem-like blocks (one shared PreTeXt counter; printed Satz and Hilfssatz have separate counters):

| printed | class | xml:id | page | PreTeXt number |
|---|---|---|---|---|
| Satz I | theorem, title "I" | gotzky-1928-satz-I | 411 (PDF 417) | I |
| Satz 1 (with Beweis) | theorem | gotzky-1928-satz-1 | 414 (PDF 420) | 1 |
| Hilfssatz 1 (with Beweis) | lemma | gotzky-1928-hilfssatz-1 | 416 (PDF 422) | 2 |
| Hilfssatz 2 (with Beweis) | lemma | gotzky-1928-hilfssatz-2 | 418 (PDF 424) | 3 |
| Hilfssatz 3 (with Beweis) | lemma | gotzky-1928-hilfssatz-3 | 418 (PDF 424) | 4 |
| Hilfssatz 4 (with Beweis) | lemma | gotzky-1928-hilfssatz-4 | 419 (PDF 425) | 5 |
| Satz 2 (with Beweis) | theorem | gotzky-1928-satz-2 | 421 (PDF 427) | 6 |
| Satz 3 (with Beweis) | theorem | gotzky-1928-satz-3 | 422 (PDF 428) | 7 |
| Hilfssatz 5 (no Beweis heading) | lemma | gotzky-1928-hilfssatz-5 | 424 (PDF 430) | 8 |
| Hilfssatz 6 (with Beweis) | lemma | gotzky-1928-hilfssatz-6 | 425 (PDF 431) | 9 |
| Hilfssatz 7 (no proof) | lemma | gotzky-1928-hilfssatz-7 | 429 (PDF 435) | 10 |
| Hilfssatz 8 (no proof) | lemma | gotzky-1928-hilfssatz-8 | 433 (PDF 439) | 11 |
| Hilfssatz 9 (no proof) | lemma | gotzky-1928-hilfssatz-9 | 434 (PDF 440) | 12 |
| Hilfssatz 10 (with Beweis) | lemma | gotzky-1928-hilfssatz-10 | 434 (PDF 440) | 13 |
| Satz 4 | theorem | gotzky-1928-satz-4 | 437 (PDF 443) | 14 |

Equations: (1)–(47), one run through the article, all `number="yes"`, ids gotzky-1928-eq-N.
(6)/(7), (14)/(15), (31)/(32) are numbered lines of a single `md`; (24), (28), (29), (30) are
numbered first lines of displays of several lines; (40) is a braced pair with one number.

Footnotes 1)–20), ids gotzky-1928-fn-N. Footnote 19 is cited four times (PDF 441 twice, 442
twice); the first mark carries the `fn`, the other three are `xref`s to it. Footnotes 12, 13
and 17 say "Vgl. 10)", "Vgl. ferner 10)", "Vgl. 13)", written as `xref`s to those footnotes.

No figures, no tables.

## 4. Numbering

Journal volume (`porism.numbering="article"`): equations run (1)–(47), as printed. Theorem
blocks: see the table above. The printed separate counters for Satz and Hilfssatz cannot be
kept.

## 5. Macros and notation

No new macros. The forms used throughout:

- k(√5): `\boldsymbol{k}(\sqrt{5})` (the field letter is bold italic in text and headings)
- Fraktur: 𝔐 `\mathfrak{M}`, 𝔐′, 𝔐₁; 𝔊 (Modulgruppe, `\mathfrak{G}`), 𝔊₁; 𝔅 (Bereich); 𝔘, 𝔗, 𝔈_{s,s′}, 𝔖_{s,s′}, 𝔖, 𝔖_ν; 𝔉_{s,s′}, 𝔉_a, 𝔉_a^{(n)}
- Real/imaginary parts ℜ, ℑ: `\Re`, `\Im`
- total positivity ≻: `\succ`; ≦ ≧: `\leqq`, `\geqq`; ≢ (≡ struck through): `\not\equiv`; ≠ (= with a stroke): `\neq`
- theta functions `\vartheta_{\kappa\lambda}`; capitals Φ, Ψ, Θ upright `\Phi, \Psi, \Theta` (conventions)
- ε `\varepsilon`; ϱ (index in § 1, ideal in § 6) `\varrho`; φ (§ 7) `\varphi`
- Spur S (italic, same letter as the substitution S): `S\frac{...}{\sqrt{5}}`
- matrices `\begin{pmatrix}...\end{pmatrix}`; a small inline matrix in Hilfssatz 6 and footnote 13 `\left(\begin{smallmatrix}...\end{smallmatrix}\right)`
- decimal comma `0{,}54`

## 6. Bibliography

No reference list; the references are in footnotes 1, 2, 4, 14 and in the introduction's text
(Hecke, Siegel). Titles marked `articletitle` / `pubtitle` as the conventions say.

## 7. Figures and tables

None.

## 8. Render risks

`\boldsymbol{k}` (amsmath, MathJax): check in the built PDF. `\iint\limits` with a Fraktur
subscript.

## 9. Unreadable

Nothing unreadable.

## 10. Looks wrong in the original (kept as printed)

- PDF 424: "Nach Hilfssstz 2" (Hilfssstz).
- PDF 428: "äquivalent sein. wenn sie beide ..." (full stop inside the sentence).
- PDF 433: "gleichzeitg".
- PDF 433, (23): the first sum runs "m = +∞" to "+∞" (surely −∞).
- PDF 438: in the integral before "an der Stelle k = 0", the denominator is printed "(t + v)₂", the 2 low like a subscript.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1928).
