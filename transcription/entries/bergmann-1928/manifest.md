# Manifest: bergmann-1928

Stefan Bergmann, *Zwei Sätze über Funktionen von zwei komplexen Veränderlichen*,
Math. Annalen 100, printed pages 399–410, PDF pages 405–416. The entry fills its pages
completely: it begins at the head of PDF 405 and ends with "(Eingegangen am 30. 7. 1927.)"
at the foot of PDF 416.

## 1. Front matter

- Title as printed: "Zwei Sätze über Funktionen von zwei komplexen Veränderlichen." (final
  period dropped, PreTeXt supplies none for a chapter title).
- Byline: "Von Stefan Bergmann in Berlin." → `<author>Stefan Bergmann</author>`.
- No abstract, date, keywords. Acknowledgement to Hammerstein is a paragraph of the
  introduction (kept in place). Received date "(Eingegangen am 30. 7. 1927.)" at the end.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (untitled opening, 4 paragraphs) | `introduction` | — | 405 |
| § 1. | section, `<title/>` | bergmann-1928-sec-1 | 405–414 |
| § 2. | section, `<title/>` | bergmann-1928-sec-2 | 414–416 |

## 3. Numbered and unnumbered items

| original | PDF | class | xml:id |
|---|---|---|---|
| Satz. (unnumbered, § 1) | 406–407 | theorem | bergmann-1928-thm-1 |
| Beweis. | 407–414 | proof | — |
| Satz. (unnumbered, § 2) | 415 | theorem | bergmann-1928-thm-2 |
| Beweis. | 415–416 | proof | — |
| Footnotes ¹)–⁷) | 406, 406, 407, 412, 414, 414, 416 | fn | bergmann-1928-fn-1 … fn-7 |
| (1) in footnote 1 | 406 | inline in fn (fn admits no md); cited via the fn | bergmann-1928-fn-1 |
| (2)–(61), with (6a), (6b), (7a), (7b), (11*) | 406–416 | md / mrow, hand tags | bergmann-1928-eq-N (eq-6a, eq-11star …) |
| unnumbered displays | 406 (1), 408 (1), 413 (2), 414 fn 5 (1) | md | — |

Inside the first proof: run-in parts I.–V. and cases 1., 2. (plain paragraphs, numbers kept
as words).

## 4. Numbering

Equation (1) stands in a footnote, so PreTeXt's own count cannot match the printed one:
every display is hand-tagged (`\tag{N}`), none has `number="yes"`. References are `xref`
with `text="custom"` and the printed label.

## 5. Macros and notation

No new macros. Notation: 𝔅 `\mathfrak{B}` (Bereich), 𝔎 `\mathfrak{K}` (Kreisbereich),
𝔳 `\mathfrak{v}` (vectors, § 2), sans-serif upright K `\mathsf{K}` (§ 2, (51), (53)),
∫∫∫∫ `\iiiint`, limes `\operatorname*{limes}`, ≦ ≧ `\leqq \geqq`, ≡, `\varphi`,
`\varepsilon`, `\theta` (closed form, (29)–(31)), ρ (looped) `\rho`, Ω `\Omega`,
old not-equal sign "=|=" `\neq`, inner product "∗" `\ast`.

## 6. Bibliography

No reference list; citations in footnotes 1, 3, 4, 7 (articletitle / pubtitle per
conventions).

## 7. Figures

None.

## 8. Render risks

`\iiiint`, `\mathfrak{v}`, `\mathsf{K}` — standard in amsmath / MathJax.

## 9. Unreadable

Nothing unreadable. Faint marks: integral subscript of (11) (PDF 408) is a damaged small 𝔅.

## 10. Looks wrong in the original (kept as printed)

See notes.md.

## 11. Judgments

See notes.md.
