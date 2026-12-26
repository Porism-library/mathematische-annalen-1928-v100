# Notes: schmidt-1928

Robert Schmidt, *Die trigonometrische Approximation für eine Klasse von verallgemeinerten
fastperiodischen Funktionen*, printed pages 334–356, PDF 340–362. File:
`source/entries/schmidt-1928.ptx`. Manifest: `manifest.md` beside this file.

## What was done

- Pass 1: read every page image with the OCR text (`./scan pagetext 340 362`); manifest written.
- Pass 2: prose from the OCR checked against the page images; every formula read from zooms
  (300 dpi, 600 dpi where a glyph was in doubt). Zooms are in `zoom/`.
- Page comments `<!-- page N (PDF M) -->` at every printed page, 334 (PDF 340) to 356 (PDF 362).
- Displays counted page by page against the file: they agree on every page (PDF 340: 4,
  342: 4, 343: 3, 344: 4, 345: 6, 346: 13, 347: 5, 348: 8, 349: 2, 350: 7, 351: 7, 352: 4,
  353: 7, 354: 7, 355: 8, 356: 7, 357: 8, 358: 10, 359: 4, 360: 10, 361: 5, 362: 6; PDF 341: none).
  The three displays after "Dann ist" on PDF 350 are written as three `md`s, as on the page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- No macros added; no figures.

## Structure

- "Einleitung und Definitionen." is an `introduction`; its heading is kept in a comment
  (the schema allows no title there), as alexits-1928 and csillag-1928 did.
- "I. Abschnitt." and "II. Abschnitt." are `section`s titled "Abschnitt" (they print no
  other title); §§ 1–6 are `subsection`s with their printed titles.

### Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. Abschnitt | 1 | `schmidt-1928-abschnitt-I` |
| § 1 | 1.1 | `schmidt-1928-sec-1` |
| § 2 | 1.2 | `schmidt-1928-sec-2` |
| § 3 | 1.3 | `schmidt-1928-sec-3` |
| § 4 | 1.4 | `schmidt-1928-sec-4` |
| II. Abschnitt | 2 | `schmidt-1928-abschnitt-II` |
| § 5 | 2.1 | `schmidt-1928-sec-5` |
| § 6 | 2.2 | `schmidt-1928-sec-6` |

The one reference to a § ("(§ 4)" in footnote 5, PDF 341) is an `xref` with the printed text.

## Block numbering (a difference the build will show)

PreTeXt numbers all theorem-like blocks on one counter, and the porism XSL only lets a
Roman-numeral title stand for a printed number. The unnumbered blocks before Satz 1 (two
definitions, the unheaded Approximationssatz, the unheaded proposition, the definition holding
1a/2a) therefore take numbers 1–5, Satz 1 prints as 6, Satz 2 as 7, Satz 2a as 8, …, the
Hilfssatz takes a number between Satz 6 and Satz 7. Every block has its printed label in an
`<!-- Original: ... -->` comment, and every reference to a Satz is an `xref` with
`text="custom"` and the printed number ("Satz <xref …>1</xref>"), as in jarnik-1928 and
krull-1928. A reviewer may prefer another way to show "Satz 2a".

## Judgments a reviewer should check

1. PDF 345, the condition on m₀: the denominator of 2ε²/… looks like an 8 at every zoom, as
   does the 3 of ε/3 in the next line in this type. Read as 3: the same glyph is read as 3 in
   ε/3 (forced by ε²/9 on PDF 346) and on PDF 347 the proof closes with ε²/3 + K²/m₀ ≦ ε²,
   which needs K²/m₀ ≦ 2ε²/3. Comment in the file.
2. PDF 347, "L₀/L ≦ L₀/L₂ = 1/m₀": the subscript of the second numerator is broken; read as 0
   (L₂ = m₀L₀). Comment in the file.
3. PDF 351, upper limit "x − L" (first integral after "Man erhält mit Rücksicht auf
   τ ≧ l ≧ L₀"): at 600 dpi the sign shows no vertical stroke, so it is kept as printed with an
   `As printed` comment; the next lines have x + L. Could be a broken plus; a reviewer with a
   better copy may want to look.
4. PDF 361, footnote 10: the superscript of the last τ is blurred and could be "(8)"; read as
   (2), matching m₂ in the same double sum. The subscripts f_{n2} and f_{n3} in that footnote
   are small; read as 2 and 3 (g = f_{n1} is built from f_{n2}, which is built from f_{n3}).
   Comment in the file.
5. PDF 351 and 352: the mean value is printed with an italic M in "M{f(x)} = lim …" (PDF 351)
   and in "Mittelwertes M{F(x)}" (PDF 352), and with a Fraktur 𝔐 everywhere else. The page
   distinguishes them on purpose ("zugleich soll 𝔐{F(x)} zur Bezeichnung des dann vorhandenen
   Mittelwertes M{F(x)} dienen"), so both are kept.
6. PDF 343: the Approximationssatz has "≦ ε" at the end of its display where the definition
   on PDF 342 has ε². Kept as printed; I did not treat it as a misprint.
7. PDF 356: "a(λ) ≠ 0" is printed with the old sign (an equals sign crossed by a vertical
   stroke); written `\neq`, with a comment.
8. The Greek letters: κ (PDF 346, 361, 362) is written `\kappa`, ϱ (PDF 357–359) `\varrho`,
   following the majority of the book's entries (see "Conventions to add").
9. Unheaded italic statements marked up as blocks: the Approximationssatz (PDF 343,
   `theorem`), "Zu jedem ε > 0 gibt es ein ϑ(ε) > 0 …" (PDF 344, `proposition`), and the
   requirements 1a/2a (PDF 344, one `definition`). The conditions α), β), γ) (PDF 352, italic)
   are plain paragraphs with their text in `<em>`, since they are hypotheses listed for a
   remark, not a statement of the author's; each has an id for the references "α) bis γ)",
   "β)", "γ)".
10. "Beweis für die Gleichwertigkeit von 1 mit 1a und 2 mit 2a." (PDF 344) is a `proof` whose
    `title` is the rest of the heading; the proofs of the Sätze carry no "Beweis" heading
    (except the Hilfssatz's) and are plain paragraphs. The Hilfssatz's "Beweis." is a `proof`
    inside the `lemma`.
11. The spaced defined terms in the two Definitions ("Wellenfunktion", "im Mittel scharf
    konvergent") are `<term>`; other spaced or italic words in the prose are `<em>`. Spaced
    words inside italic statements ("beliebigen Länge", "alle", "und zugleich", "im Mittel
    scharf") are `<em>`, so they set upright inside the italic statement.
12. The footnote mark 1) on the heading "Definition¹)" (PDF 340) is moved to the start of the
    statement (PreTeXt allows no footnote in a block heading).
13. Bold in the prose: "(V)" (PDF 347, 349) and "Nr. 3" (PDF 349) are bold on the page; written
    plain, with a comment. Bold volume numbers in the footnotes are plain, as in the other entries.
14. Footnote 10's formula is set on a line of its own inside the footnote; a `fn` holds no
    display, so it is inline `m`, with a comment. The integrals in footnote 5 run in the text
    lines and are inline.
15. "H. Weyl." in footnote 7 (PDF 343): the mark after "Weyl" looks like a period, kept so.
16. "Indizes" (PDF 360): the d and the dot of the i are broken in the print; transcribed
    "Indizes", with a comment.
17. "Die Existenz des Fourierkoeffizienten der Wellenfunktionen" (PDF 355): singular "des
    Fourierkoeffizienten" is what the page prints; kept.
18. References to Weyl's paper ("dort S. 16, Nr. 3", "dort § 4 und § 6 Schluß", PDF 349) are
    outside the book: printed text with `<!-- XREF: … not in this book -->`.

## What looks wrong in the original (kept as printed)

- PDF 351: "x − L" as the upper limit, where x + L is meant (item 3 above).

## Conventions to add

- κ (kappa) is written `\kappa`, ϱ (the looped rho of this type) `\varrho`; the book's
  entries already use these in the majority.
- A run-in spaced "Beweis für …" heading becomes a `proof` with the rest of the heading as
  its `title` (if reviewers prefer another form, PDF 344 is the place).
- Spaced defined terms inside an unnumbered Definition: `<term>`.

## Not done here

No HTML or PDF build (left to the worker and reviewer), so the render of the Fraktur in the
§ 3 and § 4 titles is unchecked.
