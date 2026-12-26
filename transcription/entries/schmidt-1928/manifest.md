# Manifest: schmidt-1928

Robert Schmidt, *Die trigonometrische Approximation für eine Klasse von verallgemeinerten
fastperiodischen Funktionen*, Math. Annalen 100, printed pages 334–356 (PDF 340–362).
The entry starts at the top of PDF 340 and fills PDF 362 to the end ("(Eingegangen am 15. 1. 1928.)");
no page is shared with baldus-1928 or bohr-1928.

## 1. Front matter

- Title (PDF 340), two lines, bold: as in `job.yml`, with no final period.
- Byline: "Von Robert Schmidt in Kiel." → `<author>Robert Schmidt</author>`, the byline kept in a comment.
- No abstract, date line at the end: "(Eingegangen am 15. 1. 1928.)" (PDF 362), a plain paragraph as in the other entries.

## 2. Divisions

| printed | page (PDF) | element | xml:id | PreTeXt number |
|---|---|---|---|---|
| Einleitung und Definitionen. | 334 (340) | `introduction` (heading in a comment) | `schmidt-1928-einleitung` | — |
| I. Abschnitt. | 338 (344) | `section`, title "Abschnitt" | `schmidt-1928-abschnitt-I` | 1 |
| § 1. Vorbereitende Betrachtungen über die Definition der Wellenfunktionen. | 338 (344) | `subsection` | `schmidt-1928-sec-1` | 1.1 |
| § 2. Übereinstimmung der Wellenfunktionen mit einer Funktionenklasse von Weyl. | 341 (347) | `subsection` | `schmidt-1928-sec-2` | 1.2 |
| § 3. Der Mittelwert 𝔐{f(x)}. | 344 (350) | `subsection` | `schmidt-1928-sec-3` | 1.3 |
| § 4. Der Mittelwert 𝔐{\|f(x)\|²} und die Fourierkoeffizienten. | 346 (352) | `subsection` | `schmidt-1928-sec-4` | 1.4 |
| II. Abschnitt. | 351 (357) | `section`, title "Abschnitt" | `schmidt-1928-abschnitt-II` | 2 |
| § 5. Vorbereitungen. | 351 (357) | `subsection` | `schmidt-1928-sec-5` | 2.1 |
| § 6. Die trigonometrische Approximation für Wellenfunktionen. | 356 (362) | `subsection` | `schmidt-1928-sec-6` | 2.2 |

## 3. Numbered and unnumbered items

| printed | page (PDF) | element | xml:id |
|---|---|---|---|
| Definition¹) (Wellenfunktion), with requirements 1., 2. | 334 (340) | `definition`; requirements are `p` with ids | `schmidt-1928-def-wellenfunktion`, `-forderung-1`, `-forderung-2` |
| Definition (im Mittel scharf konvergent) | 336 (342) | `definition` | `schmidt-1928-def-scharf` |
| Approximationssatz (unheaded, italic) | 337 (343) | `theorem` | `schmidt-1928-approximationssatz` |
| unheaded italic statement "Zu jedem ε > 0 gibt es ein ϑ(ε) …" | 338 (344) | `proposition` | `schmidt-1928-prop-gleiche-laengen` |
| requirements 1a., 2a. (italic) | 338 (344) | `definition`; `p` with ids | `schmidt-1928-def-forderungen-1a-2a`, `-forderung-1a`, `-forderung-2a` |
| Beweis für die Gleichwertigkeit von 1 mit 1a und 2 mit 2a. | 338 (344) | `proof` with title | `schmidt-1928-beweis-gleichwertigkeit` |
| Satz 1 … Satz 8, Satz 2a | 341–356 | `theorem` | `schmidt-1928-satz-1` … `-satz-8`, `-satz-2a` |
| Hilfssatz (with Beweis.) | 351 (357) | `lemma` with `proof` | `schmidt-1928-hilfssatz` |
| conditions α), β), γ) (italic) | 346 (352) | `p` with ids | `schmidt-1928-eigenschaft-alpha`, `-beta`, `-gamma` |
| equations (1)–(13) | 339–355 | `mrow number="yes"` | `schmidt-1928-eq-1` … `-eq-13` |
| footnotes 1)–10) | 334–355 | `fn` | `schmidt-1928-fn-1` … `-fn-10` |

Equations (1), (2) PDF 345; (3), (4) 346; (5), (6) 347; (7), (8) 348; (9) 350; (10) 351;
(11) 354; (12) 360; (13) 361.

## 4. Numbering

Equations (1)–(13) run through the article: `number="yes"`, matching the build's per-article
equation numbers. Blocks: PreTeXt shares one counter among definitions, theorems, the
proposition and the lemma, so "Satz 1" prints as 6, and so on (see notes). Printed labels are
kept in `Original` comments; references to Sätze are custom-text `xref`s with the printed number.

## 5. Macros and notation

No new macros. Forms used: `\varepsilon`, `\vartheta`, `\varrho`, `\kappa`, `\Lambda`,
`\leqq`/`\geqq`, `\mathfrak{P}`, `\mathfrak{Q}`, `\mathfrak{M}` (mean value; existence of the mean),
italic `M` where the page prints an italic M (PDF 351, 352), `\bar{f}` for the complex conjugate,
`\operatorname{Max}`, `\operatorname{Min}`.

## 6. Bibliography

No reference list; all citations are in footnotes (Bohr, Stepanoff, Wiener, Toeplitz, Weyl).

## 7. Figures and tables

None.

## 8. Render risks

Fraktur 𝔓, 𝔔, 𝔐 (`\mathfrak`), in titles of § 3 and § 4 too.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original

- PDF 351: upper limit "x − L" in the first integral of the estimate after "Man erhält mit Rücksicht auf τ ≧ l ≧ L₀"; the lines below have x + L. Kept as printed.
- PDF 343: the Approximationssatz ends "≦ ε" where the definition of scharfe Konvergenz (PDF 342) has ε². Kept as printed (not a misprint the page can settle).

## 11. Judgments

See notes.md.
