# Notes: jacob-1928

M. Jacob, "Über den Eindeutigkeitssatz in der Theorie der verallgemeinerten trigonometrischen
Integrale", printed pp. 278–294, PDF 284–300. File: `source/entries/jacob-1928.ptx`.

## What was done

- Pass 1: read every page image (PDF 284–300) with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every formula read from zooms
  (300–600 dpi; zooms kept in `zoom/`). Page comments `<!-- page N (PDF M) -->` at every printed
  page start. The entry begins at the title on PDF 284 and ends with "(Eingegangen am 30. 10.
  1927.)" on PDF 300; the next entry (neumann-1928) begins on PDF 301.
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays counted page
  by page against the scan: all present.
- No macros added to `main.ptx`. No figures.

## Structure

- Introduction (two unheaded paragraphs), sections §§ 1–3 (`jacob-1928-sec-1` … `-sec-3`),
  `references` "Literaturverzeichnis" (17 `biblio type="raw"`, one per numbered work), and a
  `conclusion` holding the received date (it follows the bibliography on the page).
- Satz I, Satz I′ → `theorem` titled "I", "I′". Hilfssatz I–V → `lemma` titled "I"–"V".
  The italic "Behauptung" (PDF 295) → `claim` (the original prints no heading).
- Hahn's theorem (PDF 286, "Ist f(ξ) eine in …") and the results A., B. (PDF 285–286) are in
  roman type as paragraphs of the text; I left them as paragraphs, not theorem blocks.
  **Reviewer:** check whether the house wants them as blocks.
- Hilfssatz III's heading carries "(Verallgemeinerung des Hilfssatzes II.)" in roman type: put
  into the `title` after the numeral ("III (…)"), since it is part of the heading, not the
  italic statement (PDF 293). The roman sentence "(M bedeutet …)" is a second paragraph of
  the statement, so it prints italic.
- "Frage." (PDF 292), letterspaced, kept as a word of the paragraph.

## Numbering

- (1)–(8) `number="yes"` (ids `jacob-1928-eq-1` … `-8`), with (5.1), (6.1) hand-tagged.
- (9) is the label of the whole list of four conditions (PDF 288). It is set as one display
  (aligned rows, prose in `\text`) with `\tag{9}`, so that the label is kept and "(9.4)"
  (PDF 291) can link to it. From (9) on every label is hand-tagged, because PreTeXt's
  counter cannot stay in step: the list is not an equation, and there is no (35) (the article
  goes (34), (35.1), (35.2), (36)).
- (14.2) and (14.3) (PDF 291) label lines of prose, not displays; kept as text at the start of
  paragraphs that carry the ids `jacob-1928-eq-14-2`, `-14-3`.
- Multi-line displays with one label at mid-height ((1), (8), (10), (11), (17), (27)) are one
  `mrow` with `aligned`; (12) and (32) are several `mrow`s with the tag on the row the label
  stands beside.
- Hilfssatz V a), b): `\tag*{a)}`, `\tag*{b)}` (printed at the left).
- Footnotes 1)–25) all present, in order.

## Moved or changed for PreTeXt

- Footnote 1) is on the last word of the title; hung on the first words of the text (PDF 284).
- Footnotes 16), 17), 18), 24) are on the Hilfssatz headings; placed at the start of the
  statement (PDF 293, 298).
- Footnotes 13) and 14) are at the ends of lines 5 and 6 of display (12) (PDF 290); placed
  directly after the display.
- Footnote displays (fn 10, 13, 14, 19, 20) are inline `m` (with `\displaystyle`), each with a
  comment "Displayed in the original"; the paragraphs A.–D. of fn 10 are marked by comments.
  Footnote 10 runs over from PDF 287 to 288; the printer's "(Fortsetzung der Fußnote 10) auf
  nächster Seite.)" is kept as a comment.
- The underlining of (24) (PDF 294) and of (37) (PDF 299) is not reproduced (comment at each).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 286, display after B.: integrand ends "− 2t(x)" (the letter is the t of "x + t"), for 2f(x).
- PDF 286, fn 9: "J. E. Burkill" (bibliography: J. C. Burkill).
- PDF 287, (8): "dζ" in the first integral of the bracket, where the others have dξ.
- PDF 287, fn 10 B.: upper limit of the sum printed "n=1", for n−1.
- PDF 288, (9) condition 4: "|dF(x)" with no closing bar (the same condition on PDF 286 has it).
- PDF 290, (14.1): "|φ₁(μ, v) ≦ 1" with no closing bar.
- PDF 290, fn 14: "φ₁(μ. v)" with a full stop.
- PDF 292, Satz I: "in jedem unendlichen Intervalle integrierbare" (elsewhere "endlichen").
- PDF 294, (25): last term of the numerator "2F₂(x)" where F₁ is meant; the subscript is
  clearly a 2, unlike the 1s before it. **Reviewer:** this changes the formula; please look.
- PDF 295, fn 20: the second row defines "G₁(x)", "G₂(x)" again with lim inf, where g₁, g₂ are
  meant (capital G clearly printed).
- PDF 300: Riesz's entry has no "1.", though fn 23 cites "F. Riesz 1".
- Notational oddities that are the author's, not misprints, kept as printed: lim with "μ = ∞"
  beneath; d²Φ(τ)/dτ (Hahn's notation, not dτ²); in (8) the left sides are Φ₂(τ), Ψ₂(τ) while
  the integrands have μ; (31), (31.1), (32) have sin xt where (33) has cos μt; (22) has μ/2 in
  the denominator; (13.1) and fn 14 differ in the limits (μ(v−x)/2 vs μ(v−x)).

## Faint or broken marks (sensible reading, no question)

- PDF 289, (12) second row: lower limit of the inner integral a broken 0.
- PDF 288, (9) condition 3: first F blotted.
- PDF 288, (10): a speck after "π" in the second row, ignored.
- PDF 298: exponent of (f(x)) in the second integral printed as a short stroke; read as 2.
- PDF 284, fn 1: "663" (the 3 looks like 8 at 150 dpi; the bibliography on PDF 300 has 663).

## Judgments for the reviewer

- Subscripts of Hahn's/Burkill's functions: Φ₁, Ψ₁ (1), Φ₂, Ψ₂ (7), (8), Φ₃, Ψ₃ (5)–(6.1),
  Φ₄, Φ₄,ₙ (10) onward. The subscript in (5)–(6.1) (PDF 286) has a flat top and reads as 3,
  distinct from the 2 of (7) on PDF 287.
- α (not a) throughout § 3 and Hilfssatz V (PDF 298–299), by the open, horned shape in G_α,
  T^{1−α}, Γ(α+2) and "Für α = 0" in fn 24.
- v (not ν) for the integration variable in (12)–(18) and fn 14 (rounded bottom); ν for the
  summation index in fn 19 (pointed).
- φ in the kernels φ₁, φ₀ and in (35.1), fn 13 is the curly form, `\varphi`.
- Lower/upper limits written `\varliminf`, `\varlimsup` (printed lim with a bar below/above).

## Conventions to add

- Upper and lower limits (lim with a bar above or below): `\varlimsup`, `\varliminf`.
- Upper and lower derivatives (D with a bar above or below): `\overline{D}`, `\underline{D}`.
- A label that stands at the left of a whole list of conditions (here (9)): one display of
  aligned rows with `\text`, hand-tagged, so the label stays visible and can be cited.

## Renumbered divisions

None (§§ 1–3 are sections 1–3).

## Not done

- No DOIs looked up (no network). No HTML/PDF build (not part of this job).
