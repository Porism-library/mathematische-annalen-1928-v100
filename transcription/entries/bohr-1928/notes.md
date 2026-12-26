# Notes: bohr-1928

Harald Bohr, „Über die Verallgemeinerungen fastperiodischer Funktionen“, printed pp. 357–366
(PDF 363–372). The article starts at the top of PDF 363 and ends on PDF 372 with the date
line; neither page is shared with another entry.

## What was done

- Pass 1: read all ten page images beside the OCR (`./scan pagetext 363 372`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; every formula
  read from zooms (300–600 dpi). Page comments at each printed page.
- Pass 3: `./scan validate` clean; every reference has its target.

Structure: unnumbered opening → `introduction`; articles 1.–7. → `section`s with empty
titles (`bohr-1928-sec-1` … `-7`), numbered 1–7 by PreTeXt as printed. One footnote
(`bohr-1928-fn-1`). Byline as `<author>Harald Bohr</author>`, full byline in a comment.
The date line "(Eingegangen am 7. 7. 1928.)" is a closing paragraph, as in the other entries.

Displays: 24 (PDF 364: 3, 366: 4, 367: 6, 368: 4, 369: 2, 370: 4, 371: 1), the file has 24.
Numbered: (1) PDF 364 `bohr-1928-eq-1` (`number="yes"`); (1) again PDF 368
`bohr-1928-eq-1-again` (`\tag{1}`, the same equation reversed, printed with the label (1));
(2) PDF 369 `bohr-1928-eq-2`; (3) PDF 371 `bohr-1928-eq-3`. Every "(1)", "(2)", "(3)" in the
text is an `xref`; the references to (1) go to the first one.

Macro added to `source/main.ptx`: `\ObGr` = `\mathop{\mathrm{Ob.\,Gr.}}\limits`, for Bohr's
"Ob. Gr." (obere Grenze) with its range set beneath (PDF 366, 367, 369, 370, 371).

References to other entries: "die … vorangehende Arbeit von R. Schmidt" (PDF 363) and
"Die Schmidtsche Abhandlung" (PDF 371) are `xref`s to `schmidt-1928` with the words
"Arbeit" / "Abhandlung" as custom link text.

## Judgments for the reviewer

- **Bold letters** (all pages). Bohr sets the classes **E**, **F**, **H**, **Φ** in bold
  italic → `\boldsymbol{...}`. The subscripted classes H_S, H_B, H_W, H_G and F_W look lighter
  than the bold H, F beside them (compare PDF 369: "H(E) = F" with "H_W(E) = F_W"), so they are
  plain italic. The ink is heavy throughout and the difference is not large: please check
  on PDF 368–370.
- **F(x)** (PDF 364, "Menge Φ von Funktionen F(x)"): read as plain italic F (a member of
  Φ), not the bold class **F**; the glyph is heavy but narrower than the bold F a few lines
  below.
- **"aller Hüllen H(E)"** (PDF 368, in the italic sentence of § 5): the H is printed plain,
  not bold, and without a subscript, unlike the bold **H(E)** just before it; kept as
  printed (`H(\boldsymbol{E})`). Probably meant H_G(E); not corrected.
- **Λ** in the Fourier exponents (PDF 365, 368, 370): a sloped Greek capital Lambda,
  written `\Lambda` (conventions: plain capitals). The exponential polynomial on PDF 364
  uses lower-case λ_ν.
- **⊂** (PDF 368): the round inclusion sign, `\subset`, read at 600 dpi.
- **The two framed displays** (PDF 364 (1), PDF 368 H_G(E) = H_G(F)) are `\boxed{}`; on
  PDF 368 the full stop stands outside the frame and is kept there.
- **Definitions in roman type** (PDF 369 "Eine Funktion der Klasse L² soll …", PDF 370
  "Damit eine Funktion f(x) …") are printed as ordinary indented paragraphs, not in italic
  theorem type and with no heading, so they stay paragraphs.
- **ε chain** (PDF 370): "ε₁ > ε₂ … > εₙ …", kept with the dots as printed.
- **Dashes**: the spaced dashes are `<mdash/>`, as in the other entries.
- **Journal names in the prose** are `pubtitle` (Acta math., Math. Ann., Math. Zeitschr.,
  Proc. London Math. Soc., Jahresberichten der deutschen Mathematikervereinigung,
  Mitteilungen der dänischen Akademie, Acta mathematica, Mathematischen Annalen, and the
  short "Jahresberichten" on PDF 372). Weyl's title is an `articletitle` (its „…“ dropped,
  since PreTeXt sets the quotation marks).

## Looks wrong in the original (kept as printed)

- PDF 363: "(Math Ann. Bd. 97)", with no period after "Math".
- PDF 366: "mehrererer verschiedener Möglichkeiten".
- PDF 371: "Lassen wir ε gegen Null stehen" (for "streben"), confirmed at 600 dpi.
- PDF 370: "mehr elementareren Methode", "welche die Hilfsmittel … heranziehen" (plural).
- Spelling of the name: "Besicovitsch" on PDF 363 (twice), 364 and the first time on 365
  ("vor allem Besicovitsch vorgegangen"); "Besicovitch" from PDF 365 ("Besicovitch und ich
  haben übrigens") on. Each was checked on a zoom.

## Broken type read as the word (no question for a person)

- PDF 368, § 5: "urs‿prünglichen", "daß" (damaged), "Grenzprozes‿se", "abgeschlosser.e",
  "dex" (for "der") are damaged letters; transcribed as the words, with a comment.
- PDF 366: in "unendliches Intervall −∞ < x < ∞" the x looks nearly upright; written as the
  ordinary x.

## Renumbered divisions

None (sections 1–7 keep their printed numbers).

## Conventions to add

- Bold italic letters for sets of functions are written `\boldsymbol{E}`, `\boldsymbol{\Phi}`
  (never `\mathbf`, which loses the slope and vanishes for Greek capitals).
- "Ob. Gr." (obere Grenze) with limits beneath: the macro `\ObGr` (`\ObGr_{-\infty \lt x \lt \infty}`).
- A framed formula is `\boxed{...}`.
- A label printed again for an equation already numbered is a hand `\tag{...}` on the second
  display, and references go to the first.

## Unreadable

Nothing.
