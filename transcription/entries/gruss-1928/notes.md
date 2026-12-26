# Notes: gruss-1928

Grüß, *Über Gewebe auf Flächen in dreidimensionalen allgemeinen metrischen Räumen*,
printed pp. 1–31, PDF 7–37. File: `source/entries/gruss-1928.ptx`. Figures:
`assets/gruss-1928-figure-1…5.{pdf,svg}`.

## What was done

- Pass 1: read every page image with the OCR text beside it. The manifest is in `manifest.md`.
- Pass 2: transcribed the whole article from its heading to "(Eingegangen am 20. 11. 1927.)".
  The next entry (courant-1928) begins on a new page (PDF 38), so no page is shared.
  Prose comes from the OCR, checked against the page image. All mathematics was read from zooms
  (300 dpi, and 400–1200 dpi for doubtful marks). A page comment `<!-- page N (PDF M) -->`
  marks the start of each of the 31 pages.
- Pass 3: `./scan validate` reports no schema errors, and every reference has its target.
  The validation-plus stage prints three warnings about typed quotation marks. All three are
  in the placeholder titles of `van-der-corput-1928.ptx` and `van-der-waerden-1928.ptx`, not in
  this entry, and those files are not mine to edit.
- Counts in the file: 31 page comments, 24 footnotes, 5 figures, 7 sections. There are 55
  printed equation numbers: 22 are numbered by PreTeXt ((1)–(22)) and 33 are labelled by hand
  ((24)–(35), (38)–(58)). Another 19 displays carry hand labels: 23a, 23b, 36a, 36b, 37a, 37b,
  re-displayed equations, and Satz IV's three. There are 6 theorems (Ia, Ib, Ic, II, III, IV),
  2 lemmas, 2 propositions and 7 proofs. I counted the displays page by page against the scan.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | Section 1 | gruss-1928-sec-I |
| II. | Section 2 | gruss-1928-sec-II |
| III. | Section 3 | gruss-1928-sec-III |
| IV. | Section 4 | gruss-1928-sec-IV |
| V. | Section 5 | gruss-1928-sec-V |
| VI. | Section 6 | gruss-1928-sec-VI |
| VII. | Section 7 | gruss-1928-sec-VII |

Untitled sections (`<title/>`). No reference in the book to these sections was found.

## Equation numbering (reviewer, please check)

- The article prints no equation (23); after (22) come (23a) and (23b) (PDF 19–20), then (24).
  So that the reader sees the page's own numbers, (1)–(22) are `number="yes"`. Every display from
  (24) to (58) carries `\tag{N}` (placed at the start of the line), and every reference to it is
  `xref text="custom"` with "(N)".
- The author re-displays earlier equations under their old labels. These get hand labels and
  ids with -bis/-ter/-quater:
  (6) on PDF 16 and 19 (in a different form each time), (17) on PDF 16 (with p written out),
  (25) on PDF 22, 25 and 28, (10) on PDF 22, (26) on PDF 25 and 28, and (24) on PDF 28.
  References that point at the re-displayed form ("folgt (17)", PDF 16) go to that display.
- Satz IV (PDF 32) labels its own displays (26), (27), (25), but their contents differ from the
  earlier (25), (26), (27): its (26) is the earlier (25), and its (25) the earlier (24). The labels
  are kept as printed, and the references inside Satz IV point at Satz IV's own displays.
- (3), (42) and (58) are displays of several lines. (3) and (42) have their number on the first
  line, as printed. (58) has `\tag{58}` on the third line; the page sets it between the second
  and third lines.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 11, footnote 6: "f(u, v, cos ϑ, sin ϑ) = 1, ϱ" and "= 1, ϱ(ξ₀, η₀) cos ε". The sense calls
  for 1/ϱ. The page clearly shows a comma, so it is kept.
- PDF 11, footnote 6: "cos ε" where the line before has "cos α" (and the figure has α).
- PDF 11: "Maßbe-" / "bestimmung" (the syllable is doubled across the line break).
- PDF 19: "Integrabilitätsbedingnng".
- PDF 20: "∂n̄/∂β : ∂v̄/∂β". The first numerator is a barred n, probably a turned ū.
- PDF 20: "u₀' v₀'" with no comma, in the right-hand numerator of the long fraction.
- PDF 21: in the second integral of the condition of oblique equidistance, no comma between
  ∂U/∂α and ∂V/∂α.
- PDF 22: "Gewerbekurven" for "Gewebekurven".
- PDF 26: "Ädiquistanten" for "Äquidistanten".
- PDF 30: "…erhält man: f(z) = …, muß also zu (36a) noch die Bedingung (36b) hinzufügen".
  The second clause has no subject.
- PDF 19, 20, 25, 28, 32: displays labelled with numbers already used for other formulas
  (see above).

## Faint marks read at their sensible reading (no question raised)

- PDF 16: "(… u₀'. v₀')" read as a comma.
- PDF 20: "U' f_{u'}(u₀; v₀, …": a speck read as a comma.
- PDF 23: "G(u₀. v₀)" read as a comma.
- PDF 26: "(2" as the upper limit of an integral, read as "(2)".
- PDF 30: a speck after "sein" at the end of a line, ignored.
- PDF 33: a mark like a prime after an f in a denominator, read as a speck.
- PDF 9: "Sie sei definit und speziell ≠ 0": the old ≠ sign, like every "+0" in the article.

## Questions for the reviewer (the reading changes the mathematics)

1. PDF 21, the condition of oblique equidistance: the lower limit of the first integral is
   blurred, α₁ or α₂ (it looks wider than the α₁ of the second integral). I wrote α₁, as in the
   second integral, and left a comment. Even at 1200 dpi the scan does not settle it.
2. PDF 24, "r = e^{±aφ}": the letter in the exponent is a blob, italic a or α. I wrote `a`.
3. PDF 26, Fig. 5: the angle labels are ω with a subscript I cannot read (α or β). The figure
   description says so.
4. Sloped Greek capitals Γ (PDF 10–11), Φ and Ψ (PDF 23 on): written `\Gamma`, `\Phi`, `\Psi`.
   The book's conventions leave this open ("flag each occurrence"). Every capital Greek letter
   in this entry is one of these three.
5. PDF 21–22: the Fraktur capital in 𝔍(β, α₁, α) is written `\mathfrak{J}`. In Fraktur, I and
   J share one shape, so `\mathfrak{I}` is equally possible.

## Judgments

- Unheaded statements set off in upright type, each in its own paragraph, are marked up as
  blocks: the Hilfssatz (PDF 17, named in the sentence before it) and its more general form
  (PDF 26) as `lemma`, the criterion for general webs (PDF 19) and the diagonal-net statement
  (PDF 28) as `proposition`. PreTeXt prints headings for them that the page does not have.
  Italic sentences inside running paragraphs (PDF 23 "Für gestreifte Gewebe …"; PDF 28 the
  definition of Diagonalnetze) are kept as `em` in the paragraph.
- "Beweis." → `proof`. On PDF 17 the proof of the Hilfssatz ends at "w. z. b. w."; the
  following "Ebenso schließt man …" is outside it. The proof of Satz II (PDF 18–19) runs on to
  include the proofs of Ib and Ic, which form part of the same "Beweis". "Beweis für Satz Ia."
  (PDF 26) is a `proof` with `@ref` to Satz Ia.
- The definitions numbered 1., 2., 3. (PDF 15) are ordinary paragraphs that begin with their
  number. Satz IV's three facts (PDF 32) are an `ol` inside the statement.
- Footnote 6 (PDF 11) has four displayed lines and Fig. 1 beside it. A footnote can hold neither
  a display nor a figure, so the four lines are set inline as `<m>` in the footnote, and Fig. 1
  follows the paragraph that carries the footnote. Comments mark both changes.
- Footnote 3 (PDF 7) has a second paragraph ("Vgl. auch …"). It is joined to the first, since a
  `fn` holds no `p`, and a comment marks the join.
- Footnote 18 (PDF 31): the mark stands at the end of a display. The `fn` follows the display,
  inside the same paragraph.
- Footnote 14 (PDF 20) cites "S. 8". It is an `xref text="custom"` to the display
  du₀/dv₀ = λ₀(u, v) on printed page 8 (PDF 14), where the many-valuedness is discussed.
- Spaced (gesperrt) personal names in the text and footnotes are typographic and set plain.
  Bold volume numbers in the footnotes are set plain.
- "Satz I" without a letter (PDF 17, 19) is linked to Satz Ia (custom text "I").
- (C): and (Γ): (PDF 10–11) are set at the start of their displays as `(C)\colon`.
- κ is printed in the ϰ form (PDF 33) and written `\kappa`, following the rule to prefer the
  plain form.

## Conventions to add

- The old not-equal sign (a "+" with two bars, printed "+ 0") → `\neq` (the whole article).
- An integral round a closed path, printed ∫ with a small circle below it → `\oint`.
- A quantity measured in another metric, printed with "(φ)" set under it → `\underset{(\varphi)}{\cos\omega}`.
- Sans-serif capital M (Grüß PDF 23) → `\mathsf{M}`, as for Jarník's P.
- Spaced (gesperrt) personal names → plain text; spaced words that are not names, and italic words → `em`.
- Lettered sub-labels (23a) and a missing number in the printed run → hand `\tag` from the
  first gap onward.

## References to other entries

None. All footnote references are to works outside this volume.
