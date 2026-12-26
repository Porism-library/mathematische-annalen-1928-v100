# Notes: kneser-1928

Hellmuth Kneser, *Glättung von Flächenabbildungen*, printed pp. 609–617, PDF 615–623.

## What was done

- Pass 1: read all nine pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: transcribed the entry into `source/entries/kneser-1928.ptx`. Prose taken from the OCR
  and checked line by line against 300-dpi zooms; every formula, italic word, overline and
  footnote number read from zooms (600–900 dpi where it was doubtful). Page comments at each
  printed page.
- Figures: 8 printed figures (17 panels) cropped by hand, one asset per panel,
  `assets/kneser-1928-figure-1` … `-17`; every box checked on a 150-dpi zoom before cropping.
  Composite figures (1, 3, 4, 5, 6) are an outer `figure` holding a `sidebyside` of subfigures,
  so PreTeXt letters them (a), (b), (c) as printed. Figs. 7 and 8 are two figures side by side,
  as printed. No captions are printed (only labels), so captions are empty.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 5 sections plus an introduction, 1 conjecture, 8 footnotes, 8 figures (13 subfigures),
  0 displays. None of the pages prints a display; all formulas are inline.

## Judgments for the reviewer

- PDF 615: the italic statement after "Beispiele führen zu der Vermutung:" is a `conjecture`
  (no heading in the original; PreTeXt adds "Vermutung"/"Conjecture").
- PDF 615, fn 2: "In einer demnächst in den Math. Annalen erscheinenden Arbeit" (Hopf). I gave
  it only an `XREF` comment naming hopf-1928 as a *possible* target. The note names no title,
  and Hopf's article printed just before this one may not be the paper meant (it could be a
  later part).
- Footnotes 6, 7, 8 ("a. a. O. ³)"): the ³) is an `xref` to footnote 3 with custom text "³)".
- "§ 1" (PDF 619, 623) is an `xref` with custom text "§ 1" to `kneser-1928-sec-1`.
- "Teilfigur 4" (PDF 620) is an `xref` to the whole of Fig. 4.
- Overlines: 𝔄̄, 𝔅̄, F̄, Ḡ appear only where the page prints a bar (PDF 616–617: the lifts to
  the covering surface, and "Eine Abbildung von F̄ auf Ḡ", "die Ecken von F̄"). Elsewhere F, G,
  𝔄, 𝔅 are plain, as printed.
- PDF 617, fn 5: the letter in "e kleiner als d", "Durchmesser e", "e : 3" is an italic e
  (closed loop), not ε (the conventions' open ε). Written `e`.
- Figure placement: each figure is placed next to the paragraph it interrupts (Figs. 1, 3/4, 5,
  7/8 before it, Figs. 2 and 6 after it), with a comment that says where it stands in the original.
- Fig. 3 is wider than the text block in the original; its three panels are set at 32% each.
- Fig. 6b's vertex labels are tiny and only partly legible; the description says so.

## Looks wrong in the original (kept as printed)

- PDF 617, fn 5: "Abstaud" (turned n) for "Abstand". Comment in the source.
- PDF 620: the middle panel of Fig. 3 is captioned "Fig. 3a." though the text calls it Fig. 3b.
  PreTeXt letters it (b); the printed caption is recorded in a comment.
- PDF 621: "durch einzige Vollseite b₀r" (no "eine"). Kept, no comment needed.
- PDF 621: "Die zu oberst nahe bei einander gelegenen Punkte seien auf p₀ abgebildet": p₀ occurs
  nowhere else (the vertex in question is p*). Zoomed at 900 dpi: the page prints p with a
  subscript 0. Kept.
- PDF 622: "dies letzteren". Kept.
- PDF 623: "(Eingegangen am 21 11. 1927.)", no full stop after 21. Kept, with a comment.

## Faint or broken marks (sensible reading, comment in source)

- PDF 616: the u of "Durchmesser" (§ 1) is damaged.
- PDF 620: the final n of "verfahren" is broken (OCR "verfahrer").
- PDF 622: "zu" ends a line with no hyphen and "nächst" begins the next. Written "zunächst".
- PDF 622: the prime of v₁′ sits a little high and to the left. Read as v₁′, as on PDF 623.
- PDF 618 fn 6 "S. 303" and PDF 622 fn 8 "S. 308": both zoomed at 900 dpi. They differ as
  printed, and each is kept.

## Unreadable

Nothing.

## Renumbered divisions

None. § 1–§ 5 keep their numbers as sections 1–5.

## Conventions to add

- Overlined Fraktur letter (lift of a map to the universal covering): `\overline{\mathfrak{A}}`.
- A reference to a footnote by its number in a later note ("a. a. O. ³)") is an `xref` to the
  footnote with `text="custom"` and the printed mark ("³)").
