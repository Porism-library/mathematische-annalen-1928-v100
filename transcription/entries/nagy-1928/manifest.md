# Manifest: nagy-1928

Julius v. Sz. Nagy, "Über die charakteristischen Zahlen einer Kurve vom
Maximal-Klassenindex", Math. Annalen 100, printed pp. 164–178, PDF pp. 170–184.
German. The entry starts at the top of PDF 170 and ends with "(Eingegangen am 25. 5. 1926.)"
on PDF 184; the next entry (nagy-1928-2) begins on PDF 185.

## 1. Front matter

- Title (PDF 170), with footnote 1 on its last word: "Diese Abhandlung wurde am 17. Mai
  1926 der ungarischen Akademie der Wissenschaften vorgelegt." PreTeXt allows no `fn` in a
  `title`; the footnote is hung on the first words of § 1.
- Byline: "Von Julius v. Sz. Nagy in Klausenburg." → `<author>Julius v. Sz. Nagy</author>`.
- Date received at the end: "(Eingegangen am 25. 5. 1926.)" — kept as a closing paragraph.

## 2. Divisions

| printed | title | PreTeXt | xml:id | PDF |
|---|---|---|---|---|
| 1. | Einleitung | 1 | nagy-1928-sec-1 | 170 |
| 2. | Elementare Deformationen | 2 | nagy-1928-sec-2 | 171 |
| 3. | Die Anwendbarkeit der Deformationen γ, δ, ε auf eine im Endlichen liegende einzügige Kurve C n-ter Klasse vom Maximal-Klassenindex und vom Geschlechte eins | 3 | nagy-1928-sec-3 | 172 |
| 4. | Die Einwirkungen der Elementardeformationen auf die Klasse und die Anzahl der Doppeltangenten … ohne Wendetangente | 4 | nagy-1928-sec-4 | 175 |
| 5. | Im Endlichen liegende einzügige Kurven vom Maximal-Klassenindex und vom Geschlechte eins | 5 | nagy-1928-sec-5 | 176 |
| 6. | Im Endlichen liegende Kurven … vom Geschlechte null | 6 | nagy-1928-sec-6 | 177 |
| 7. | Im Endlichen liegende irreduzible Kurven … vom Geschlechte p | 7 | nagy-1928-sec-7 | 178 |
| 8. | Irreduzible und reduzible Kurven … ohne Wendetangente | 8 | nagy-1928-sec-8 | 179 |
| 9. | Kurven vom Maximal-Klassenindex mit einer Wendetangente | 9 | nagy-1928-sec-9 | 182 |
| 9. (sic, second "9.") | Algebraische Kurven vom Maximal-Klassenindex | 10 | nagy-1928-sec-10 | 184 |

## 3. Numbered items

| printed | class | xml:id | PDF |
|---|---|---|---|
| I. (Hauptsatz, no heading word) | theorem, title "I" | nagy-1928-thm-I | 170–171 |
| II. | theorem, title "II" | nagy-1928-thm-II | 171 |
| III. | theorem, title "III" | nagy-1928-thm-III | 171 |
| IV. | theorem, title "IV" | nagy-1928-thm-IV | 176–177 |
| Fig. 1 | figure | nagy-1928-fig-1 | 174 |
| Fig. 2 | figure | nagy-1928-fig-2 | 182 |
| footnotes 1–10 | fn | nagy-1928-fn-1 … -fn-10 | 170–182 |

No numbered equations. Unnumbered displays: PDF 170 (1), 171 (1), 177 (2), 178 (2
systems of 4 lines each), 179 (1), 180 (2: one of two lines, one of one line). Total 9.

## 4. Numbering

Journal volume, `porism.numbering="article"`; sections 1–9 as printed; the tenth section is
printed "9." again and is numbered 10 by PreTeXt.

## 5. Macros and notation

- Arc over two points (Â͡B, Elementarbogen): new macro `\arc{#1}` = `\overset{\frown}{#1}`.
- C̄ → `\overline{C}`; C^(0), C^(1), C^(p) → `C^{(0)}` etc.; Γ (sloped) → `\Gamma` (conventions).
- ≦, ≧ → `\leqq`, `\geqq` (conventions). Old not-equal "=|=" under the sums (PDF 178) → `\neq`.
- ≡ in A_{r+1} ≡ A_1 (PDF 174).

## 6. Bibliography

None; references are in footnotes. "A." abbreviates the author's earlier paper (fn 2).

## 7. Figures

- Fig. 1, PDF 174, crop box (78, 330, 144, 97) pt → nagy-1928-figure-1.
- Fig. 2, PDF 182, crop box (82, 352, 98, 53) pt → nagy-1928-figure-2.

## 8. Render risks

`\overset{\frown}{…}` for the arcs; `\substack` under `\sum`.

## 9–11. Unreadable / looks wrong / judgments

See notes.md.
