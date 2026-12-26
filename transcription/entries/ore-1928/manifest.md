# Manifest: ore-1928

Öystein Ore, *Abriß einer arithmetischen Theorie der Galoisschen Körper. (Erste Mitteilung.)*,
Math. Annalen 100, printed pages 650–673 (PDF 656–679). Root element `chapter`, id `ore-1928`.

## 1. Front matter

- Title as printed (two lines, then "(Erste Mitteilung.)" on its own line): kept as one title.
- Byline (PDF 656): "Von Öystein Ore in New Haven (Conn.) (U. S. A.)." → `<author>Öystein Ore</author>`,
  the byline recorded in a comment.
- No abstract, date line at the end: "(Eingegangen am 23. 1. 1928.)" (PDF 679), kept as a closing paragraph.

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| (untitled introduction) | 656–657 | `introduction` | — |
| Kapitel 1. Zerlegungskörper, Trägheitskörper und Regularkörper. | 658 | `section` | ore-1928-kap-1 |
| § 1. Übersicht über die Hilbertschen Gruppen. | 658 | `subsection` | ore-1928-kap-1-sec-1 |
| § 2. Der Zerlegungskörper. | 660 | `subsection` | ore-1928-kap-1-sec-2 |
| § 3. Der Trägheitskörper. | 662 | `subsection` | ore-1928-kap-1-sec-3 |
| § 4 Der reguläre Fall. | 663 | `subsection` | ore-1928-kap-1-sec-4 |
| § 5. Der Regularkörper. | 666 | `subsection` | ore-1928-kap-1-sec-5 |
| § 6. Die Einheitswurzeln (mod 𝔓^{eα}). | 668 | `subsection` | ore-1928-kap-1-sec-6 |
| Kapitel 2. Hilfssätze über irreguläre Relativkörper vom Primzahlgrade. | 669 | `section` | ore-1928-kap-2 |
| § 1. Bestimmung der Relativdifferente. | 669 | `subsection` | ore-1928-kap-2-sec-1 |
| § 2. Der binomische Fall: ρ = ep. | 671 | `subsection` | ore-1928-kap-2-sec-2 |
| § 3. Der trinomische Fall: ρ < pe. | 673 | `subsection` | ore-1928-kap-2-sec-3 |
| § 4. Anwendung auf relativ-zyklische Körper. | 677 | `subsection` | ore-1928-kap-2-sec-4 |

## 3. Numbered items

Numbering restarts in Kapitel 2 (§§, displays, Sätze).

- Kapitel 1 displays (1)–(42), ids `ore-1928-k1-eq-N`, all hand-tagged `\tag{N}`.
- Kapitel 2 displays (1)–(36), ids `ore-1928-k2-eq-N`, all hand-tagged.
- Kapitel 1 Satz 1–8 (PDF 661, 661, 663, 665, 666, 666, 667, 669): `theorem`, ids `ore-1928-k1-satz-N`, title = bare number.
- Kapitel 2 Satz 1–6 (PDF 672, 673, 675, 676–677, 677, 679): `theorem`, ids `ore-1928-k2-satz-N`, title = bare number.
- Two unheaded italic statements (PDF 664): `proposition`, ids `ore-1928-k1-prop-binomisch` (contains (28)),
  `ore-1928-k1-prop-hilbert` (contains (30)).
- Footnotes 1–13 (numbered per page in print, sequentially here), ids `ore-1928-fn-N`.

## 4. Numbering scheme

Journal-volume build numbering; displays hand-labelled because of the restart; Sätze carry their printed
number as title.

## 5. Macros and notation

No new macros. Fraktur 𝔓, 𝔔, 𝔭, 𝔮, 𝔡 (`\mathfrak`); `\pmod{}` for "(mod …)"; `\operatorname{mod}` with
`\left( \right)` where the modulus is tall; `\operatorname{modd}` for the double modulus (PDF 662);
`\not\equiv` for the struck-through ≡; `\leqq`, `\geqq` per conventions; substitution applied to a number
written `Z:\omega` as printed.

## 6. Bibliography

Footnote citations only (Hilbert 1894, Dedekind 1894, Ore I/II, Hensel 1908, Speiser 1919, Hüttig 1907,
Hensel 1916, Wahlin 1915); marked up with `articletitle`/`pubtitle`.

## 7. Figures

None.

## 8. Render risks

Overbrace with superscript (PDF 660); nested fraction exponents (PDF 668–669, 677, 679).

## 9–11. Unreadable / looks wrong / judgments

See `notes.md`.
