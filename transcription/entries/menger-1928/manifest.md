# Manifest: menger-1928

Karl Menger, *Untersuchungen über allgemeine Metrik*, Math. Ann. 100, printed pp. 75–163,
PDF 81–169 (offset +6). Begins at the head of PDF 81; ends on PDF 169 before nagy-1928.

## 1. Front matter

- Title (PDF 81): "Untersuchungen über allgemeine Metrik." (period dropped in `title`).
- Byline (PDF 81): "Von Karl Menger in Wien." → `<author>Karl Menger</author>`, byline kept in a comment.
- Inhaltsübersicht (PDF 81): Einleitung 75; Erste Untersuchung. Theorie der Konvexität 76;
  Zweite Untersuchung. Die euklidische Metrik 113; Dritte Untersuchung. Entwurf einer Theorie
  der n-dimensionalen Metrik 142. Set as a `tabular` in a `paragraphs` titled Inhaltsübersicht.
- No abstract, no keywords. Closing "(Eingegangen am ...)" to be checked on PDF 169.

## 2. Divisions and identifiers

| printed | element | xml:id | PDF |
|---|---|---|---|
| Inhaltsübersicht | `assemblage` in chapter `introduction` | menger-1928-inhalt | 81 |
| Einleitung | `section` (see notes, Renumbered divisions) | menger-1928-einleitung | 81 |
| Erste Untersuchung: Theorie der Konvexität | `section` | menger-1928-u1 | 82 |
| 1.–12. (Erste) | `subsection` | menger-1928-u1-sec-N | 82– |
| Zweite Untersuchung: Die euklidische Metrik | `section` | menger-1928-u2 | 119 |
| Vorbemerkung | `introduction` of u2 (after the list of sections) | — | 119/120 |
| 1.–8. (Zweite) | `subsection` | menger-1928-u2-sec-N | 120– |
| Dritte Untersuchung: Entwurf einer Theorie der n-dimensionalen Metrik | `section` | menger-1928-u3 | 148 |
| I. Analyse der Abstandsmetrik; II. Die n-dimensionale Metrik | `subsection` | menger-1928-u3-I, menger-1928-u3-II | 148– |
| 1.–3. (I), 1.–8. (II) | `subsubsection` | menger-1928-u3-I-sec-N, menger-1928-u3-II-sec-N | 148– |

Each Untersuchung prints its own list of sections under its heading: kept as a list in the
section's `introduction`.

The Einleitung is an unnumbered heading in the original. It became a section, since an
introduction cannot hold a titled `paragraphs`, so the Untersuchungen are sections 2, 3, 4.
Section numbers as printed restart in each Untersuchung; PreTeXt's subsection numbers keep the
printed number as the last component. Numbered items, labels and judgments: see `notes.md`.

## 3. Numbered items

Filled in during pass 2; see the end of this file and the notes (theorem-like blocks
are run-in "Satz", italic statements, numbered displays "(1)", hand-marked displays such as
"(†)").

Footnote ids: menger-1928-fn-K, K counted through the whole article (the original restarts
at 1) on each page); each with `<!-- Original: footnote N) on page P -->`.
Displays: menger-1928-eq-...; theorem-like: menger-1928-satz-...

## 4. Numbering

Article numbering (`porism.numbering="article"`); printed display labels such as (†),
(†) reused on several pages, are hand-written `\tag{\dagger}` and so on.

## 5. Macros and notation

- Distances written as juxtaposed letters `ab`, `a_n b_n`; `\geqq`, `\leqq` per conventions.
- Fraktur letters where printed, per conventions.
- Betweenness triples printed as letters with a bar? ("abc" for b zwischen a und c) — read on images.

## 6. Bibliography

None; citations are in footnotes (Pasch, Fréchet, Menger's Dimensionstheorie Bericht, etc.).

## 7. Figures

None. The braced schemata of letters (PDF 84–85) and of dots (PDF 86–87) are typeset as arrays.
An unused crop, assets/menger-1928-figure-1, was made while deciding (see notes).

## 8. Render risks

Braced schemata (implication arrays of betweenness triples) as `\left.\begin{array}...` displays.

## 9. Unreadable

See notes.

## 10. Looks wrong in the original

See notes.

## 11. Judgments

See notes.

## 12. Advice for the authors

None.
