# Notes: ore-1928

Entry: Öystein Ore, *Abriß einer arithmetischen Theorie der Galoisschen Körper. (Erste Mitteilung.)*,
printed pages 650–673, PDF 656–679. File: `source/entries/ore-1928.ptx`.

## What was done

- Pass 1: read the OCR of PDF 656–679 and every page image; manifest in `manifest.md`.
- Pass 2: transcribed page by page. Prose comes from the OCR, checked against the page image. Every
  display and dense line is read from zooms (270–600 dpi, in `zoom/`). Page comments are
  `<!-- page N (PDF M) -->`. The entry begins at its title (top of PDF 656, the page holds nothing
  else) and ends with "(Eingegangen am 23. 1. 1928.)" on PDF 679, which also holds nothing else.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML/PDF build was made
  (left to the worker and reviewer).
- Displays were checked against each page as it was transcribed, not counted again in a separate pass.

## Structure decisions (reviewer, please check)

- **Kapitel → `section`, § → `subsection`.** Kapitel 2 restarts § numbering (§ 1–4), its display
  numbering (1)–(36) and its Sätze (1–6). Because of the restart, every numbered display has a hand
  `\tag{N}` and an id that names its chapter (`ore-1928-k1-eq-N`, `ore-1928-k2-eq-N`), and no display uses
  `number="yes"`.
- **Sätze**: each `Satz N.` is a `theorem` whose `title` is the bare printed number, and is preceded by
  `<!-- Original: Satz N. (Kapitel K) -->`. The standing rules give this treatment to Roman numerals. I
  applied it to the arabic numbers because the build's own counter would number the Sätze of Kapitel 2
  as 9–14. **Check in the build** that the title is shown as the number. If the porism XSL only does
  this for Roman numerals, the heading will read e.g. "Theorem 9 (1)" and needs a decision.
- **Two italic statements without a heading** (PDF 664): "Man kann die Primzahl π so wählen …" (holding
  display (28)) and "Wenn e ≢ 0 (mod p) ist, besteht …" (holding (30)). They are set as their own italic
  paragraphs, so following the standing rule they are `proposition` blocks with no title. PreTeXt will
  add a heading and a number that the original does not print.
- The italic Hauptsatz in the introduction (PDF 657) sits inside a sentence after a colon, so it stays
  `<em>` in the paragraph. Upright parts of it ("(mod 𝔓^α)", "(α … )") stay outside the `em`.
- Hilbert's definitions "I.", "II.", "III." (PDF 658) are kept as plain paragraphs that begin with the
  numeral. Nothing refers to them.
- References to "Kapitel 1/2", "§ 1", "§ 4", "Kap. 1, § 6", "Kap. 2, § 2", "Satz N" and "(N)" inside the
  entry are `xref text="custom"` with the printed words.
- References to Ore I, Ore II, Hensel and Dedekind point outside the book, and carry `<!-- XREF: … not
  in this book -->` where they name a numbered place.
- The page footnotes 1)–3), 4), 5)–6), … are numbered straight through as fn-1 … fn-13 (the print also
  numbers them straight through: 1–13).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Kapitel 1 | section 1 | ore-1928-kap-1 |
| Kapitel 2 | section 2 | ore-1928-kap-2 |
| Kap. 1, § 1–§ 6 | subsections 1.1–1.6 | ore-1928-kap-1-sec-1 … -sec-6 |
| Kap. 2, § 1–§ 4 | subsections 2.1–2.4 | ore-1928-kap-2-sec-1 … -sec-4 |

The book's other entries do not refer to these divisions.

## Conventions to add

- "(mod X)" is written `\pmod{X}`. Where the modulus is a tall fraction or exponent, it is
  `\left(\operatorname{mod} X\right)`.
- Kronecker's double modulus "modd" (PDF 662) is written `\operatorname{modd}`.
- A substitution applied to a number, printed "Z:ω", is written `Z:\omega`.
- Ore's ϱ-shaped rho is written `\rho` (plain form, following "clarity over typography").
- The old not-equal sign (+ with a stroke), as in "ε₀ ≠ 1" (PDF 668), is written `\neq`.
- Theorems whose arabic numbering restarts inside an article: title = bare printed number (see above).

## Latin or Greek: for the reviewer

- **PDF 666 (36), (37), and Satz 7/8 (PDF 667, 669)**: the exponent of τ in (36) and the numerator in (37)
  are read as Latin a₀. In this small type the glyph is close to the α of "hohes α" on the same page.
  a₀ was chosen because Satz 8 names it "die in der Normalkongruenz (36) vorkommende Konstante a₀",
  matching the constant a of Satz 4, and because the glyph matches a₀ in Satz 8's display. A comment in
  the file marks it.
- **PDF 676 (29)**: the exponent of the first π₀ is read as c, the same small round glyph as the c in
  π₀^{c+1} of (30) on that page. It could be taken for e.
- **PDF 668, footnote 11** (Wahlin's title "The Equation x^? − A = 0 (p)"): the exponent is a small round
  letter, read as e. It might be q.

## What looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 658: "Zerlegungskörper von P", with an italic P where 𝔓 is meant.
- PDF 662: (18) has "mod P_Z^{α−δ}" (italic P), "ω in ω^p (mod P)" (a heavy Latin P), and "das Primideal
  P_Z in (16)", where the text elsewhere has 𝔓_Z.
- PDF 665: "eine Substitution Z in G_T an": Z belongs to G_Z (Satz 3). Confirmed at 600 dpi.
- PDF 667: "λ' ≡ λ₀ p^{−s}". The λ of (37) has no subscript. Kept.
- PDF 674: the paragraph ends "… + 1 ist" with no full stop, before Satz 3 on the next page.
- PDF 676: in the first display, both λ₀^p and λ₁^p terms have the exponent p(γ+1). Confirmed at 600 dpi.
- PDF 677: the roots are "π, επ, επ², …, ε^{p−1}π" (the third has π², not ε²π).
- PDF 678: "wann diese Kongruenz p Wurzeln in K hat" ends with no full stop.
- PDF 678: f′(π) ≡ −τ^b π₀^{c−1} π^{r−1}: the page prints c−1 (from (33) one would expect c+1). Confirmed at
  600 dpi.
- PDF 679, Satz 6: "… − π₀β₀ ≡ (mod 𝔓^α)", with nothing between ≡ and the modulus.

## Faint or broken marks (kept at their sensible reading, each with a comment)

- PDF 659 (5): the mark after G_{V₂} looks like a full stop; read as a comma.
- PDF 664: "daher" prints as "daner" (the h has lost its ascender).
- PDF 667, Satz 7: a stray mark before the minus of "e − 1".
- PDF 670 (6): "(i = 1. 2, …)", with a full-stop-like mark; read as a comma.
- PDF 674 (16): the subscript 0 of π₀^{c+1} is broken to a dot. In (19) a stray mark follows a subscript 0.
- PDF 675: the closing parenthesis of the last display is broken.
- PDF 676: "vorausse en": the "tz" of "voraussetzen" has not printed.
- PDF 678: the "!" of "1!" in (34) looks like an apostrophe, and the final 1 of the exponent p+ρ−1 in the
  last display but one is broken to a dot.
- PDF 657, footnote 3: the page prints "Zur Theorie der algebraischen Zahlen I". Kept; it is not an OCR
  error.

## Unreadable

Nothing.
