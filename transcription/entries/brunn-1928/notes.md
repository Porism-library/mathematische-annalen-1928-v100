# Notes: brunn-1928

Entry: Hermann Brunn, "Fundamentalsatz von den Stützen eines Eigebietes", printed pp. 634–637,
PDF 640–643. File: `source/entries/brunn-1928.ptx`.

## What was done

- Pass 1: read the four page images with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext 640 643`, checked line by line against 300-dpi zooms;
  every formula and every Fraktur symbol read from zooms (600 dpi for the display, the
  superscripts of 𝔎, the relation signs and the doubtful marks listed below). Line-end
  hyphens removed (Allgemeinheit, Mathematik, gestreckten, verschiedenen, herabgesunken,
  Halbstrahlen, Beweis, Begrenzungspunkte, Parallelflächen, Erweiterung, Erweiterungskugel,
  Verbindungsstreckenkörper, gehört, behauptet, möglich, gehörige, Anwendung, vorhanden,
  ebensowenig).
- Pass 3: `./scan validate` clean, every reference has its target.

Counts: 17 paragraphs (including the closing date and received date), 4 footnotes, 1 display
(PDF 641; the only display in the entry, which has no others on PDF 640, 642, 643),
no sections, no figures, no theorems, no macros added.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 642: "Fürs folgende mag gemerkt werden. daß ..." — a full stop where a comma is
  expected. Comment in the source.
- PDF 643, first line: "die Fläche 𝔓_ϱ nicht erreicht" — Fraktur 𝔓 (the body), although by
  the author's convention (PDF 641) the surface would be Latin P_ϱ, as in "Punkt von P_ϱ"
  and "muß P_ϱ ... erreichen" below. Comment in the source.
- PDF 643: "bis C in der Lage C_1 einen ersten belegten Halbstrahl H_1 enthält", then
  "Tangentialebene T an C_0" and later "heiße es wieder C_0": the cone is C_1 once, C_0
  after. Comment in the source.
- PDF 643: "Somit kann 𝔎_ϱ^e nicht existieren" — subscript plain ϱ, where the ball whose
  existence was assumed is 𝔎^e_{ϱ'} (subscript with a prime, clearly printed earlier on
  the page). Kept without the prime; no comment in the source, listed here only.
- PDF 642: "welche in allen Vollkugeln 𝔎_ϱ ... enthalten sind" — read literally an
  intersection; the next paragraph ("mindestens zu einer Erweiterungskugel") shows the
  union is meant. Author's wording, kept.
- PDF 641 display: no "+" between π/2² and the dots ("π/2 + π/2² … + π/2ⁿ"). Kept.

## Faint or broken marks (sensible reading kept, comment in the source)

- PDF 640, footnote 4: "Über" prints without visible umlaut dots ("Uber"); read "Über".
- PDF 643: "den Kegelwinkel von 0 aus": the 0 is broken (left half only, looks like a small C).
- PDF 642: a speck over the e of "Punkte e" is noise.

## Judgments for the reviewer

- ϱ written `\varrho` (the looped rho the page prints), as gruss-1928 does.
- The dots of the display are on the baseline: `\ldots` (PDF 641).
- "ri ≡ V" (PDF 640): triple bar, `\equiv`. "T' ∥ T" (PDF 642): `\parallel`.
  "\overline{e e_λ} ≧ ϱ' − ϱ" (PDF 643): two bars, `\geqq` per convention.
- Superscripts on 𝔎: r (𝔎_ϱ^r, four places on PDF 642) distinguished from the prime
  (𝔎_ϱ', once, PDF 642) at 600 dpi.
- The letterspaced "e i n e r" (PDF 642) is `<em>einer</em>`.
- Footnote 4's article title keeps its printed quotation marks as `<q>` inside
  `<articletitle>`, as baldus-1928 does.
- "e" in "Punkte e", "ein e kein m" (PDF 642) settled as italic e, not ε, at 600 dpi.

## Renumbered divisions

None.

## Conventions to add

- ρ: the looped rho of this type is written `\varrho` (gruss-1928, brunn-1928).

## References to other entries

None.
