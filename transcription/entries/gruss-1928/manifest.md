# Manifest: gruss-1928

Gerhard Grüß, *Über Gewebe auf Flächen in dreidimensionalen allgemeinen metrischen Räumen*,
Mathematische Annalen 100, printed pages 1–31 (PDF 7–37). Root element `chapter`, id `gruss-1928`.

## 1. Front matter

- Title as printed (PDF 7), with the final full stop dropped.
- Byline: "Von Gerhard Grüß in Berlin." → `<author>Gerhard Grüß</author>`; "in Berlin" kept in a comment.
- No abstract, date, keywords. The article closes with "(Eingegangen am 20. 11. 1927.)" (PDF 37), kept as the last paragraph.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (untitled opening text) | `introduction` | (none) | 7–8 |
| I. | section 1, `<title/>` | gruss-1928-sec-I | 8 |
| II. | section 2 | gruss-1928-sec-II | 12 |
| III. | section 3 | gruss-1928-sec-III | 16 |
| IV. | section 4 | gruss-1928-sec-IV | 19 |
| V. | section 5 | gruss-1928-sec-V | 24 |
| VI. | section 6 | gruss-1928-sec-VI | 27 |
| VII. | section 7 | gruss-1928-sec-VII | 33 |

The text never cites a section by number.

## 3. Numbered items

Theorem-like blocks (printed "Satz", spaced type, statement italic):

| printed | class | xml:id | PDF |
|---|---|---|---|
| Satz Ia | theorem, title "Ia" | gruss-1928-satz-Ia | 16 |
| Satz Ib | theorem, title "Ib" | gruss-1928-satz-Ib | 16 |
| Satz Ic | theorem, title "Ic" | gruss-1928-satz-Ic | 16 |
| Hilfssatz (named in the sentence before; upright statement) | lemma | gruss-1928-hilfssatz | 17 |
| Beweis. | proof | n/a | 17 |
| Satz II | theorem | gruss-1928-satz-II | 18 |
| Beweis. | proof | n/a | 18–19 |
| criterion ("folgendes Merkmal"), upright, no heading | proposition | gruss-1928-merkmal | 19 |
| Satz III | theorem | gruss-1928-satz-III | 19–20 |
| Beweis. | proof | n/a | 20–22 |
| Beweis für Satz Ia. | proof `@ref` Satz Ia | n/a | 26 |
| general Hilfssatz, upright, no heading | lemma | gruss-1928-hilfssatz-allg | 26 |
| Beweis. | proof | n/a | 27 |
| "Das Netz (26) ist das Diagonalnetz …", upright, no heading | proposition | gruss-1928-diagonalnetz | 28 |
| Satz IV | theorem | gruss-1928-satz-IV | 32 |
| Beweis. | proof | n/a | 32–33 |

Equations: printed (1)–(22) are sequential → `number="yes"`, ids gruss-1928-eq-N.
No (23) is printed; then come (23a), (23b), (24)–(35), (36a), (36b), (37a), (37b), (38)–(58).
Because (23) is missing, everything from (24) on is labelled by hand (`\tag{N}`), and every
reference to it is `xref text="custom"`. Re-displayed equations carrying an earlier label are
labelled by hand too: (6) twice (PDF 16, 19), (17) (PDF 16), (25) three times (PDF 22, 25, 28),
(10) (PDF 22), (26) twice (PDF 25, 28), (24) (PDF 28); the displays of Satz IV printed
(26), (27), (25) (PDF 32), labels already in use for other formulas, are labelled as printed.

Figures: Fig. 1 (PDF 11, beside footnote 6), Fig. 2 and Fig. 3 (PDF 17), Fig. 4 (PDF 21),
Fig. 5 (PDF 26). None has a caption beyond the label. ids gruss-1928-fig-1…5, images
assets/gruss-1928-figure-1…5.

Footnotes 1–24, ids gruss-1928-fn-1…24.

## 4. Numbering

Journal volume, article numbering (project.ptx). Equations as above; theorems keep their
Roman numerals as titles.

## 5. Macros and notation

No macros added. ≠ (printed as "+" with two bars, old form) → `\neq`. ≦ → `\leqq`.
Fraktur 𝔅 (Bereich), 𝔍 (integral function, PDF 21–22) → `\mathfrak`. Sans-serif M
(PDF 23–24) → `\mathsf{M}`. Integral round a closed path (∫ with a small circle below) →
`\oint`. Quantities measured in the φ-metric, printed with "(φ)" set under them (PDF 25–26)
→ `\underset{(\varphi)}{…}`. ϱ, ϑ, φ → `\varrho, \vartheta, \varphi`; κ (ϰ form) → `\kappa`.

## 6. Bibliography

Footnote references only; kept in the footnotes as printed, journal titles in `pubtitle`.

## 7. Figures

Five line drawings, cropped from the scan (`./scan crop`), not redrawn.

## 8. Render risks

`\underset`, `vmatrix`, `\sqrt[4]`, nested `array` in (5); all standard amsmath.

## 9. Unreadable

None fully unreadable. Uncertain: lower limit of the first integral, PDF 21 (α₁ or α₂);
the letter in the exponent of r = e^{±aφ}, PDF 24 (a or α); the subscripts of the angle
labels in Fig. 5.

## 10. What looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.
