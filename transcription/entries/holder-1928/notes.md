# Notes: holder-1928

Otto Hölder, *Der zweite Mittelwertssatz der Integralrechnung für komplexe Größen*,
printed pages 438–444, PDF 444–450. File: `source/entries/holder-1928.ptx`.

## What was done

- Pass 1: read all seven pages with the OCR text beside them, and wrote `manifest.md`.
- Pass 2: transcribed the whole article, from the heading on PDF 444 to the date of receipt
  on PDF 450. The prose comes from the OCR, checked against the page images. Every formula was
  read from zooms (300–900 dpi). Page comments are placed at each printed page.
  Four sections (1.–4., printed titles kept), equations (1)–(14) numbered `number="yes"` in
  their printed order, 7 footnotes, 2 figures (cropped, not redrawn), and one `ol` (1., 2., 3.).
- Pass 3: `./scan validate`: clean, and every reference has its target.
- Display count by page, scan against file: 444: 6/6, 445: 3/3, 446: 2/2, 447: 5/5, 448: 6/6,
  449: 7/7, 450: 1/1, plus the 2 displays of fn. 7 (see below).
- No macros added.

## Judgments a reviewer should check

1. **Footnote 7 (PDF 450): its two displays are inline.** PreTeXt allows no `md` inside `fn`
   (tried: schema error). I set them as `<m>\displaystyle ...</m>` with a comment, "Displayed in the original".
2. **Footnote 7 (PDF 450): upper limits of the two integrals.** Both are broken in the print:
   the first looks like a small x or a damaged ∞, the second is two specks. The sentence needs
   the integrals over 0 … +∞, the analogue of (13), so I supplied `\infty`, with an `UNREADABLE`
   comment. Equation (13) prints "+∞". Whether the footnote had "+" cannot be seen.
3. **Footnote 7 (PDF 450): ψ(z) in the first denominator.** At 700 dpi the letter has a flat top
   like z, while the second denominator has ψ(x). Kept as printed, with an `As printed` comment.
   It may be a damaged x.
4. **(9) (PDF 447): upper limit of the sum.** It prints "n−" and then a broken digit. I supplied 2
   (the sum before it runs to ν = n−2, and so do the sums on PDF 448), with an `UNREADABLE` comment.
5. **(8) (PDF 447): upper limit "ν = n−1".** The n is faint and broken (the OCR has "ı."). Read as n,
   with a comment.
6. **Footnote 2 (PDF 445): "Werke 3 (1876)".** The bold volume number is worn. Its flat top
   matches the 3 of the date "29. 3. 1928" on PDF 450, not the round 8 of "1876", so I read 3.
   The OCR has "8".
7. **Date of receipt (PDF 450): "29. 3. 1928".** Read as 3 for the same reason. The OCR has 8.
8. **Footnote 4 (PDF 446): "Minkcwski".** At 800 dpi the fourth letter is an open c, unlike the
   closed o of "von" beside it. Kept as printed, with a comment. It may be a broken o.
9. **Figure captions.** The page prints only "Fig. 1." and "Fig. 2.", so `caption` is empty
   (PreTeXt supplies "Figure 1/2"). In-text "Fig. 1", "Fig. 2" are `xref text="custom"`.
   The figures are set side by side, as printed.
10. **Index letters.** The subscript index in Δ_ν, D_ν, ξ_ν, x_ν comes to a point at the bottom,
    so I read ν, following the conventions for v / ν. The second summation index on PDF 447 is ϱ
    (`\varrho`). The angle on PDF 450 is γ (Greek), not y.
11. **Spacing in the limits of sums.** The page prints both "ν=0" below and "ν=n−1" above
    (with "ν=") on some sums and a bare "n−2" on others. Kept as printed, sum by sum.

## Looks wrong in the original (kept as printed)

- PDF 446, fn. 4: "Minkcwski" (see above).
- PDF 450, fn. 7: ψ(z) beside ψ(x) (see above).

## Faint marks (sensible reading, no question)

- PDF 444: a speck under "kann" in "Fall kann man" is ignored.

## Renumbered divisions

None (sections 1–4 keep their printed numbers).

## Conventions to add

- Display mathematics inside a footnote: PreTeXt's schema allows no `md` in `fn`. Set it as
  `<m>\displaystyle ...</m>` in the running text of the footnote, preceded by
  `<!-- Displayed in the original; a footnote allows no md. -->`.

## Cross-references

Footnotes 2 and 5 cite works outside the book (Gauß, Werke 3; Comptes Rendus 145; Göttinger
Gelehrte Anzeigen 1894; Journ. f. d. reine u. angew. Math. 79). Each has an
`XREF: ..., not in this book` comment. The article cites no other entry of the volume.
