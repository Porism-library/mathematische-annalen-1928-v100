# Notes: alexits-1928

Entry: G. v. Alexits, "Über die Annäherung einer stetigen Funktion durch die Cesàroschen Mittel
ihrer Fourierreihe", printed pp. 264–277, PDF 270–283. File: `source/entries/alexits-1928.ptx`.

## What was done

- Pass 1: read every page image with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; every formula read from zooms
  (300 dpi, 400–600 dpi for subscripts and exponents). Page comments `<!-- page N (PDF M) -->`
  at each printed page; two of them fall inside a display (PDF 274 inside the chain begun on
  PDF 273) or a theorem (PDF 280, 282).
- Pass 3: `./scan validate` is clean, every reference has its target.
- Counts: 7 Sätze + 3 unheaded italic statements as `theorem`; equations (1)–(21), all
  `number="yes"`; 9 footnotes; 4 sections; 10 article numbers kept in the text. I counted the
  displays on each page against the file and they agree (PDF 270–283: 4, 5, 6, 6, 4 plus the
  continued chain, 6, 5, 5, 9, 7, 6, 5, 4, 5).
- No macros added; `main.ptx` unchanged. No figures.

## Judgments for the reviewer

1. **"Einleitung" heading (PDF 270).** The schema allows no `title` on `introduction` and no
   `paragraphs` inside one. The introduction is an `introduction` element, and the printed
   word "Einleitung." is recorded only in a comment, so it does not appear in the output.
   The book should settle this once (see "Conventions to add").
2. **Article numbers 1.–10.** These run on across the § divisions. Subsections would print
   1.1, 2.1, ..., so the numbers are kept as text at the head of their paragraph
   (`<p xml:id="alexits-1928-art-N">1. ...`), each with an `Original` comment. Nothing in the
   entry refers to them.
3. **Unheaded statements set in italics** (PDF 271, 271, 272) are marked up as `theorem`
   without a title, following the standing rule. PreTeXt will give them a heading and a number
   that the original does not print. Bernstein's "beiden Sätze" are printed as one italic run
   ("... Im Falle α = 1 aber ist ..."), so they are one `theorem`, not two.
4. **Footnote 5 on "Satz I"** (PDF 273). It hangs on the first word of the statement, because
   a title may not hold a footnote. Recorded in a comment.
5. **Footnote 9** "a. a. O. ⁴)" (PDF 283) is an `xref` to footnote 4 with the link text "4)".
6. **§ references** in the introduction ("im § 1", "im § 3", "Im § 2", "im § 4") are `xref`s with
   `text="custom"` and the printed "§ N". **Satz references** link the numeral only
   ("Satz <xref>II</xref>", "des Satzes <xref>IV</xref>"), so the inflected word stays as printed.
7. **Two-case displays** (5), the display in Satz IV, and (18) print a left side followed by
   two stacked right sides, each with its condition. Each is one `mrow` holding an `array`, with
   one number where the original has one.

## Readings of damaged or faint marks (kept at the sensible reading, with a comment)

- PDF 272: "in [0, 2π] gleichmäßig." after the display in the preview theorem. The i of "in"
  is faint ("tn" in the OCR), and the period at the end of the display is printed.
- PDF 275: the lower entry of the binomial in the first line after (4) is a damaged n (it
  looks like p). The lower limit of the first integral in art. 3 is printed "2n+'" with a
  broken 1.
- PDF 276: the subscript in (8) is blurred. I read it as G₆, the next in the run G₄, G₅; p. 271
  (PDF 277) then speaks of "G₁(x), ..., G₆(x)".
- PDF 277: the S in (9) is printed upright. It is written as the italic S used everywhere else.
- PDF 279: "Behauptung" has a damaged B that looks like a raised R ("Rehauptung" in the OCR).
- PDF 280: "welches sich" (damaged s) and "welchem" (damaged e).
- PDF 283: "besitzt" (damaged b).
- PDF 281: a speck after "< 2π." at the end of the display; ignored.

## Readings that a reviewer may wish to confirm

- PDF 282, Satz VI: the exponent in O((log n)^2 / n) is a small blurred digit. I read it as 2
  from its flat foot; it is consistent with Lebesgue's theorem applied to (18) with α = 1.
- PDF 279: the display in art. 7 has 1/h² (the exponent is small but legible).
- PDF 279–283: the overlined Fraktur A (𝔄̄) is a different set from 𝔄 (Satz IV: "auf der
  Menge 𝔄̄ aus 𝔄"). It is written `\overline{\mathfrak{A}}`. The Fraktur B on PDF 283 is 𝔅.
- PDF 280, 281: the exponent on (𝔄̄·J) is a 0 (zero), written `^0`.
- The sequence index x_ν (PDF 278) is read as ν, from its pointed bottom, as the conventions say.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 275: in the second line after (4), `\frac{H h^{1+δ}}{n^δ π}`. The sense calls for
  h^{−(1+δ)}, but the page prints 1+δ. A comment marks it.
- PDF 281: X(t) = 1/(t−x) ∫ₓᵗ [f(u) − f(x)] dx. The differential is printed dx, though the
  variable of integration is u. A comment marks it.
- PDF 270, 272, and later: the sums ∑_{k=1}^{n} start at k = 1, as printed.

## Conventions to add

- **Unnumbered "Einleitung" before numbered §§ in an article**: record the heading in a
  comment on `introduction` (schema forbids a title there), or decide otherwise for the book.
- **Run-on article numbers without titles inside § divisions** (1., 2., ... across §§): kept as
  text at the start of the paragraph, with an `Original` comment and an xml:id on the `p`.
- **Volume numbers in bold** in footnote citations (e.g. "**4** (1912)") are set in plain type,
  like gruss-1928.
- **Page ranges** "S. 1—104" are written with `<ndash/>`.

## Renumbered divisions

None (§ 1–§ 4 are sections 1–4).
