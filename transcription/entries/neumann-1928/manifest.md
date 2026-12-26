# Manifest: neumann-1928, "Zur Theorie der Gesellschaftsspiele"

Mathematische Annalen 100, printed pages 295–320, PDF pages 301–326. The article fills its
pages: it begins at the top of PDF 301 (the previous entry, jacob-1928, ends on PDF 300) and
ends on PDF 326 with "(Eingegangen am 24. 7. 1927.)" (baldus-1928 begins on PDF 327).

## 1. Front matter

- Title: "Zur Theorie der Gesellschaftsspiele" with the footnote mark 1) (PDF 301).
- Byline: "Von J. v. Neumann in Berlin." → `<author>J. v. Neumann</author>`, byline kept in a comment.
- No abstract, date of receipt at the end: "(Eingegangen am 24. 7. 1927.)", kept as the last paragraph.

## 2. Divisions

| printed | PreTeXt | xml:id | pages (PDF) |
|---|---|---|---|
| Einleitung (unnumbered) | section 1 | neumann-1928-einleitung | 301–304 |
| I. Allgemeine Vereinfachungen | section 2 | neumann-1928-sec-I | 304–308 |
| II. Der Fall n = 2 | section 3 | neumann-1928-sec-II | 308–312 |
| III. Beweis des Satzes Max Min = Min Max | section 4 | neumann-1928-sec-III | 313–317 |
| IV. Der Fall n = 3 | section 5 | neumann-1928-sec-IV | 317–322 |
| V. Ansätze für n > 3 | section 6 | neumann-1928-sec-V | 322–326 |

Numbered articles inside each section (bold run-in "1.", "2.", ...) are `paragraphs` with the
number as title: neumann-1928-einl-1, -einl-2; -I-1, -I-2; -II-1 … -II-4; -III-1 … -III-3;
-IV-2, -IV-3 (IV's article 1 carries no printed number; its first paragraph is
neumann-1928-IV-1); -V-1 … -V-3.

## 3. Numbered and labelled items

- No numbered equations.
- Footnotes 1)–17), neumann-1928-fn-1 … fn-17 (fn 14's mark is printed twice, PDF 323).
- Labelled items, referred to in the text:
  - Definition of the game, parts α)–ε) (PDF 302–303): `definition` neumann-1928-def-gesellschaftsspiel; δ) is neumann-1928-def-delta.
  - Definition of "Spielmethode" (PDF 305–306): `definition` neumann-1928-def-spielmethode.
  - Items 1., 2., 2′. (PDF 306): neumann-1928-I-1-item-1, -item-2, -item-2prime.
  - Relations 1.–5. (PDF 311): neumann-1928-II-4-rel-1 … -rel-5.
  - Property (K) (PDF 313): `definition` with title (K), neumann-1928-def-K.
  - Behauptungen α), β) (PDF 314): neumann-1928-III-2-alpha, -beta.
  - The italic claim on PDF 315: `claim` neumann-1928-claim-saddle.
  - α), β) in IV.3 (PDF 322): neumann-1928-IV-3-alpha, -beta.
  - Conditions 1.–3. (PDF 324–325): neumann-1928-V-2-cond-1 … -cond-3.

## 4. Numbering

Journal volume, porism.numbering="article". The four unnumbered blocks (3 definitions, 1
claim) get PreTeXt numbers 1–4; the original prints no heading or number for them.

## 5. Macros and notation

No macros added. Forms used throughout:
- Max, Min: `\operatorname{Max}_\xi`, `\operatorname{Min}_\eta`; with a range set under the operator: `\mathop{\operatorname{Max}_{\xi_1}}\limits_{\substack{...}}`.
- ≦ ≧: `\leqq`, `\geqq` (conventions); identity ≡: `\equiv`; old "=|=": `\neq`.
- Fraktur: `\mathfrak{G}` (game), `\mathfrak{S}` (Spielmethoden), `\mathfrak{A}`, `\mathfrak{B}`, `\mathfrak{M}`.
- Greek: `\vartheta`, `\varepsilon`, `\varrho` (ϱ_1, …, PDF 324), sloped Σ as `\Sigma`.
- Coalition constants M_{1,2} (section IV) and M_{\{μ_1,…,μ_k\}} (section V; the small brackets read as braces).

## 6. Bibliography

None; the one citation (Borel, Comptes rendus 1927) is in footnote 9.

## 7. Figures and tables

None.

## 8. Render risks

Stacked ranges under Max/Min (`\substack`, `\mathop…\limits`); `\text{Wert für }` in a display.

## 9. Unreadable

Nothing wholly unreadable; several tiny second-order subscripts are uncertain (see notes).

## 10–11. What looks wrong; judgments

See notes.md.
