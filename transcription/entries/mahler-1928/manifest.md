# Manifest: mahler-1928, "Über einen Satz von Mellin"

Printed pages 384–398, PDF pages 390–404. The article starts at the top of PDF 390 and fills
PDF 404, with the date of receipt at the end; bergmann-1928 starts on PDF 405.

## 1. Front matter

- Title: "Über einen Satz von Mellin." (PDF 390)
- Byline: "Von Kurt Mahler in Göttingen." → `<author>Kurt Mahler</author>`
- No abstract. The introduction (unheaded, PDF 390) comes before "Kapitel I."
- Dateline at the end: "Krefeld, den 29. März 1927." and "(Eingegangen am 11. 11. 1927.)" (PDF 404)

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (introduction) | `introduction` | — | 390 |
| Kapitel I. | section 1 (empty title) | `mahler-1928-kap-1` | 390 |
| I. (in Kapitel I) | subsection 1.1 (empty title) | `mahler-1928-kap-1-teil-1` | 390 |
| II. (in Kapitel I) | subsection 1.2 (empty title) | `mahler-1928-kap-1-teil-2` | 393 |
| Kapitel II. | section 2 (empty title) | `mahler-1928-kap-2` | 399 |

Articles 1.–19. are numbered straight through both chapters. Each one is a `paragraphs`
whose title is the bare printed number (`mahler-1928-art-1` … `mahler-1928-art-19`), so the
printed numbers stay visible. Articles 1–5 are in Kapitel I, part I; 6–12 in part II; 13–19 in Kapitel II.

## 3. Numbered items

| printed | class | xml:id | PDF |
|---|---|---|---|
| Satz I. | theorem (title "I") | `mahler-1928-satz-1` | 398–399 |
| Satz II. | theorem (title "II") | `mahler-1928-satz-2` | 403–404 |

No equation numbers are printed. Footnotes 1) and 2) on PDF 390 → `mahler-1928-fn-1`, `mahler-1928-fn-2`.
Classes A, B, C (PDF 391) are labels in a display that the text cites ("Klasse A"). They stay as text.

## 4. Numbering

A journal volume: no equation numbers to reproduce. The theorems keep their Roman numerals as titles.

## 5. Macros and notation

No new macros. R(·) and J(·) for real and imaginary part are printed as plain italic R and J here
(not Fraktur), so they are written `R`, `J`. Fraktur 𝔉 is `\mathfrak{F}`. ≦/≧ are `\leqq`/`\geqq`
(conventions). ϑ is `\vartheta`, ε is `\varepsilon`. ϱ_k (PDF 400, 402) is `\varrho`. The integral
written with bars over and under (∫…∫ from 0 to ∞, PDF 393, 398, 400–403) is
`\underset{0}{\overset{\infty}{\overline{\underline{\int\cdots\int}}}}`. The old not-equal sign
(= with a vertical stroke, PDF 398, 401, 404) is `\neq`.

## 6. Bibliography

None. Two footnotes cite Mellin (Acta soc. scient. fennicae) and Landau (Archiv der Math. und Physik).

## 7. Figures and tables

None.

## 8. Render risks

Nested `aligned` with a right brace (PDF 393). Binomials with a negative upper entry, `\binom{-s}{l}`.

## 9. Unreadable

None. Broken glyphs that the context settles are listed in notes.md.

## 10–11. What looks wrong; judgments

See notes.md.
