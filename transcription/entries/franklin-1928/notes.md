# Notes: franklin-1928

Philip Franklin, "A Set of Continuous Orthogonal Functions", printed pp. 522–529,
PDF pp. 528–535. In English.

## What was done

- Pass 1: read every page image with `./scan pagetext 528 535` beside it; manifest in
  `manifest.md`.
- Pass 2: transcribed the article into `source/entries/franklin-1928.ptx`. Prose from the
  OCR, checked line by line against 300-dpi zooms of every paragraph; every display read
  from zooms, with the dense or doubtful places at 600 dpi (summation limits in (2) and
  S_n, the exponents in (15), (18), (19), the end of (30), the fractions of the series and
  of (6), the subscript of x_c).
- Pass 3: `./scan validate`: clean, every reference has its target.

## Structure

- Five numbered sections, `franklin-1928-sec-1` … `sec-5`; PreTeXt's numbers 1–5 are the
  printed ones. No renumbered divisions.
- Byline as `<author>Philip Franklin</author>`, the printed byline in a comment.
- Displays (1)–(33) all `number="yes"`, in the article's own run; ids
  `franklin-1928-eq-N`. One unnumbered display (the series 0, 1/2, 1/4, …, PDF 529).
  Displays per page: 1, 4, 4, 10, 5, 7, 3, 0 = 34, as in the scan.
- Multi-line displays with one printed label: the label is on the row where the page sets
  it ((1): the v_2 row, the label being centred on the block; (2): the f_{n+1} row;
  (3): the f_3 row; (5) and (21): the first row).
- Theorem I (PDF 533) and Theorem II (PDF 534) as `theorem` with titles "I", "II";
  "theorems I and II" (PDF 534) are `xref`s with custom text.
- Footnotes 1)–4) (numbered continuously in this article), `franklin-1928-fn-1` … `fn-4`.
- The closing lines "Massachusetts Institute of Technology." and
  "(Eingegangen am 20. 12. 1927.)" are paragraphs at the end of § 5.
- `T_n = Σ C_i f_i` (PDF 529, last line) is run into the sentence on the page, so it is
  inline, not a display.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 529, display (2): the sum runs from h = 1 (f_0 = 1 would need h = 0); also the
  radicand is ∫ v_{n+1}(t)² dt, not the norm of the bracket. Comment `As printed` on the
  sum.
- PDF 530: S_n = Σ_{i=1}^n A_i f_i, while (4) and (5) start at i = 0. Comment.
- PDF 530: "bonded" for "bounded" ("the intervals bonded by consecutive points"). Comment.
- PDF 531: "und" for "and" ("L(x) und T_n(x)"). Comment.
- PDF 533: "runction" for "function". Comment.
- PDF 533, display (30): "x_2 − x = x − x_1", the x printed without subscript (x_c is
  meant). Comment.
- PDF 534, § 4: "the set of function used" (singular); kept without comment.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 529 and 530: the numerators of 3/4, 3/8 in the series and of 3/2^k in (6) are
  blurred so that 3 and 8 look alike in this heavy type; read 3 (the definition of a_n
  gives a_4 = 3/4, a_6 = 3/8).
- PDF 532: "at most ε, cf. (8)": a speck over the comma makes it look like a semicolon;
  read as a comma.
- PDF 533: the final n of "expansion" is broken.
- OCR misreadings corrected silently from the image: "Tontinuous", "Introduetion",
  "coonstruct", "& series", "ooincides", "Iteither", "ihese", "cnses", "erpanded",
  "muliiples", "continwiy", "wi*h", "the’ p_n", etc.

## Judgments for the reviewer

- The subscript of the point of continuity (PDF 533, 534) is read c (x_c): no crossbar
  at 600 dpi, unlike the e of "be" beside it.
- (19), PDF 532: exponent of (H_1 − ε) read 3 and of ε read 2, at 600 dpi.
- The small fractions of displays (1), (3) and the series are written `\tfrac`, as printed
  small; those in (6), (7), (14), (17), (22), (24) are `\frac`, as printed full-size.
- The row of dots in (1) is written as a run of `\cdots`.
- "Max" in (17) is upright, `\mathrm{Max}`.
- Footnote 4: "2nd ed." has "nd" as a superscript on the page; written "2nd" (comment).
- Footnote 1 cites Haar's 1910 paper in Math. Annalen 69, outside this book
  (`XREF` comment); it is not haar-1928.

## Renumbered divisions

None.

## Conventions to add

None needed: ε `\varepsilon`, ≦ ≧ `\leqq` `\geqq`, η `\eta`, as the conventions file has them.
