# Transcription conventions: Mathematische Annalen, Volume 100

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/mathematische-annalen-1928-v100-glyphs.png`.

## Glyphs

- **a / α**: italic a has a closed, round bowl with an upright right stem ending in a short tail; α is wider and lower, open on the right, its two strokes crossing into small horns at the right Write: `a, \alpha`. (see PDF 651)
- **u / μ**: italic u is open at the top with a right stem; μ has a long descender on the left (as subscripts in a double sum the descender is still visible) Write: `u, \mu`. (see PDF 705)
- **v / ν**: italic v (a coordinate, with u) has a rounded bottom and a curl at the top right; ν (a summation index) comes to a point at the bottom, its left arm curved and heavier Write: `v, \nu`. (see PDF 451, 536, 705)
- **s / σ / o**: σ is a round bowl with a horizontal flick at the top right; italic s is an open S-curve; o is a plain closed oval with no flick Write: `s, \sigma, o`. (see PDF 536)
- **ε / ϑ / τ**: epsilon is the open two-bowl form (ɛ), never the set-membership sign (no ∈ seen in the volume); theta is the looped script form ϑ; τ has a curled stem and no left foot Write: `\varepsilon, \vartheta, \tau`. (see PDF 340)
- **ξ η ζ τ**: Greek coordinates as defined in words in bergmann-1928: ξ with three stacked curves, η with long right descender, ζ a single curve with tail, τ Write: `\xi, \eta, \zeta, \tau`. (see PDF 405)
- **≦ / ≤ / ⩽**: the less/greater-or-equal signs have two horizontal bars under the angle (≦, ≧); no single-bar or slanted-bar form was seen Write: `\leqq, \geqq`. (see PDF 270, 705)
- **ℜ (real part)**: real part is a Fraktur R, not an italic R and not the abbreviation Re Write: `\Re`. (see PDF 203)
- **Fraktur letters**: Fraktur capitals and lower case (𝔄, 𝔅, 𝔉, 𝔊, 𝔐, 𝔓, 𝔭, ...) are distinct symbols from the italic ones and must be kept Write: `\mathfrak{A}, \mathfrak{B}, \mathfrak{F}, \mathfrak{p}`. (see PDF 230, 405, 651, 758)
- **𝔊 / 𝔖**: Fraktur G and Fraktur S are much alike in this type (hartogs-1928 uses the domain 𝔊, 𝔊_ν and the strips 𝔖_1, 𝔖_2 a line apart); 𝔊 has a closed lower bowl with a stroke into it at the right, 𝔖 is an open S-curve. Settle each from the text where the letter is introduced ('Gebiet 𝔊', 'Streifen 𝔖') Write: `\mathfrak{G}, \mathfrak{S}`. (see PDF 223)
- **upright sans-serif P**: Jarník writes Landau's lattice-point remainder as an upright sans-serif P (P_Q(x)), unlike the italic A_Q, J_Q beside it Write: `\mathsf{P}`. (see PDF 705)
- **sloped Greek capitals**: Greek capitals in formulas are printed sloped (Φ_i in ackermann-1928); whether to write the slanted (var) form or the plain upright capital is a house decision Write: `\Phi`. (see PDF 651) **Settled (gruss-1928, PDF 10, 23):** the slope is the period's math italic, not a separate symbol, so write the plain capitals `\Gamma, \Phi, \Psi, ...`. Use a `\var...` form only where one entry prints both a sloped and an upright form of the same capital with different meanings, and note that there.

## Markup

- **cited titles in footnotes**: the volume sets every part of a reference in plain roman, so the markup records what the parts are. Write a journal or book title as `<pubtitle>` and the title of an article or paper as `<articletitle>`; the author, volume, year and pages stay plain text, and a title's own punctuation and quotation marks stay inside the element. (see PDF 7, gruss-1928 fn. 2–3)
- **misprints in formulas**: a wrong or missing sign or bracket in a formula is kept as printed, with a comment `<!-- As printed: ... -->` saying what the page shows. Do not supply it silently, and do not supply it with a comment either (e.g. `\int_{(1)}^{(2}`, `G(u_0. v_0)`). (see PDF 23, 26)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
