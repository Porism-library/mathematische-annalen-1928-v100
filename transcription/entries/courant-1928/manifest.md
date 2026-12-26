# Manifest: courant-1928

R. Courant, K. Friedrichs, H. Lewy, *Über die partiellen Differenzengleichungen der
mathematischen Physik*, Math. Annalen 100, printed pp. 32–74, PDF 38–80.
File: `source/entries/courant-1928.ptx` (root `chapter`, `xml:id="courant-1928"`).

## 1. Front matter

- Title as printed (PDF 38): "Über die partiellen Differenzengleichungen der mathematischen Physik."
- Byline: "Von R. Courant, K. Friedrichs und H. Lewy in Göttingen." → three `<author>`.
- No abstract, date of receipt at the end: "(Eingegangen am 1. 9. 1927.)" (PDF 80), kept as a paragraph.
- The entry begins at the top of PDF 38 and ends on PDF 80 before menger-1928 (PDF 81); no shared page.

## 2. Divisions

| printed | element | xml:id | PDF |
|---|---|---|---|
| (untitled opening) | introduction | — | 38–39 |
| I. Der elliptische Fall. | section | courant-1928-I | 39 |
| § 1. Vorbemerkungen. | subsection | courant-1928-I-s1 | 39 |
| 1. Definitionen. | subsubsection | courant-1928-I-s1-1 | 39 |
| 2. Differenzenausdrücke und Greensche Umformungen. | subsubsection | courant-1928-I-s1-2 | 40 |
| § 2. Randwertprobleme und Eigenwertprobleme. | subsection | courant-1928-I-s2 | 43 |
| 1. Die Theorie des Randwertproblems. | subsubsection | courant-1928-I-s2-1 | 43 |
| 2. Beziehungen zu Minimumproblemen. | subsubsection | courant-1928-I-s2-2 | 45 |
| 3. Die Greensche Funktion. | subsubsection | courant-1928-I-s2-3 | 46 |
| 4. Eigenwertprobleme. | subsubsection | courant-1928-I-s2-4 | 47 |
| § 3.⁸⁾ Zusammenhänge mit dem Problem der Irrwege. | subsection | courant-1928-I-s3 | 48 |
| § 4. Grenzübergang zur Lösung der Differentialgleichung. | subsection | courant-1928-I-s4 | 53 |
| 1. Die Randwertaufgabe der Potentialtheorie. | subsubsection | courant-1928-I-s4-1 | 53 |
| 2. Beweis der Hilfssätze. | subsubsection | courant-1928-I-s4-2 | 56 |
| 3. Die Randbedingung. | subsubsection | courant-1928-I-s4-3 | 58 |
| 4. Anwendbarkeit der Methode auf andere Probleme. | subsubsection | courant-1928-I-s4-4 | 61 |
| 5. Das Randwertproblem von ΔΔu = 0. | subsubsection | courant-1928-I-s4-5 | 61 |
| II. Der hyperbolische Fall. | section | courant-1928-II | 64 |
| § 1. Die Gleichung der schwingenden Saite. | subsection | courant-1928-II-s1 | 64 |
| § 2. Über den Einfluß der Wahl des Gitters. Die Abhängigkeitsgebiete … | subsection | courant-1928-II-s2 | 67 |
| § 3. Grenzübergang bei beliebigen rechteckigen Gittern. | subsection | courant-1928-II-s3 | 68 |
| § 4. Die Schwingungsgleichung in drei Variablen. | subsection | courant-1928-II-s4 | 71 |
| Anhang. Ergänzungen und Verallgemeinerungen. | paragraphs (end of § 4) | courant-1928-II-anhang | 73 |
| § 5. Beispiel einer Differentialgleichung erster Ordnung. | subsection | courant-1928-II-s5 | 73 |
| § 6. Die Wärmeleitungsgleichung. | subsection | courant-1928-II-s6 | 73 |
| § 7. Die allgemeine lineare homogene Differentialgleichung zweiter Ordnung in der Ebene. | subsection | courant-1928-II-s7 | 75 |
| § 8. Das Anfangswertproblem einer beliebigen hyperbolischen linearen Differentialgleichung zweiter Ordnung. | subsection | courant-1928-II-s8 | 78 |

## 3. Numbered items

- No theorem-like blocks.
- Equations: numbering restarts in Part II, so every label is written by hand with `\tag`.
  - Part I: (1)–(9), (11)–(14), (16) as displays (`courant-1928-I-eq-N`); (10) and (15)
    are displays inside footnotes 18 and 19 (set inline there; references to them point at the
    footnote); (10) and (15) are displayed again on PDF 62–63 (`-I-eq-10-bis`, `-I-eq-15-bis`).
  - Part II: (1)–(30) (`courant-1928-II-eq-N`), with re-displays (1) on PDF 68
    (`-II-eq-1-bis`), (16) and (17) on PDF 74 (`-II-eq-16-bis`, `-II-eq-17-bis`, the latter
    with a different binomial).
- Figures: Fig. 1–11 (`courant-1928-fig-N`), no printed captions; cropped to
  `assets/courant-1928-figure-N.{pdf,svg}`.
- Footnotes 1–28 (`courant-1928-fn-N`), numbered through the article.
- Page targets for printed page references: `courant-1928-p36-definit`, `-p38-solvable`,
  `-p39-minimum`, `-p47-assumptions`, `-p48-boundary`, `-p49-facts`.

## 4. Numbering

Journal volume, `porism.numbering="article"`. Sections (Parts I, II) print as 1, 2
(renumbered); subsections and subsubsections keep their printed numbers. Equations
hand-labelled throughout.

## 5. Macros and notation

No new macros. Notation: Δ (`\Delta`), Fraktur ℜ, 𝔖 for boundary expressions
(`\mathfrak{R}`, `\mathfrak{S}`), barred subscripts for backward differences
(`u_{\bar{x}}`), double sums `\mathop{\sum\sum}_{G_h}`, reversed prime `u^{\backprime}`,
dotted difference `\dot{u}`, κ (`\kappa`), ϱ (`\varrho`), `\mathrm{tg}`, ≦ (`\leqq`).

## 6. Bibliography

None; references in footnotes 2, 5, 15, 20, 22, 24 (pubtitle/articletitle markup).

## 7. Figures

Fig. 1 (PDF 56) nested squares; Fig. 2 (PDF 57) rectangle P₀…Q₂; Fig. 3, 4 (PDF 59)
boundary strip; Fig. 5, 6 (PDF 65) sublattices, triangle of dependence; Fig. 7 (PDF 67);
Fig. 8, 9 (PDF 68); Fig. 10 (PDF 72) octahedron; Fig. 11 (PDF 79) plane lattice.

## 8. Render risks

`\backprime` (amssymb; MathJax AMSsymbols), `\mathfrak`, `\binom`.

## 9. Unreadable

Nothing unreadable. Doubtful: denominator subscript in (27) (PDF 77); a vs α subscripts in
Part II § 4, § 8 (PDF 71, 72, 79, 80).

## 10–12

See `notes.md`.
