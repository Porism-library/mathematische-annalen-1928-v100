# Notes: trefftz-1928

E. Trefftz, *Konvergenz und Fehlerschätzung beim Ritzschen Verfahren*, printed pp. 503–521, PDF 509–527.
The entry starts at its heading on PDF 509 and ends with "(Eingegangen am 24. 11. 1927.)" on PDF 527.
franklin-1928 starts on PDF 528, so no page is shared with a neighbour.

## What was done

- Pass 1: I read every page image beside the OCR (`./scan pagetext 509 527`) and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/trefftz-1928.ptx`. The prose comes from the OCR, corrected against the
  page images. Every formula was read from zooms (300–600 dpi). There is a page comment at the start of
  every printed page (503–521).
- Pass 3: `./scan validate`: **clean**, and every reference has its target.
- Displays counted page by page against the scan; they agree: 510: 1, 511: 1, 512: 3, 513: 3, 514: 6,
  515: 7, 516: 9, 517: 7, 518: 5, 519: 3, 520: 5, 521: 7, 522: 4, 523: 6 (seven labels, since (53) and (54)
  share one display), 524: 5, 525: 4, 526: 2, 527: 1.
- No figures or tables. No footnotes. No new macros. `source/main.ptx` is unchanged.

## Numbering

- The printed run of equation numbers skips **(6)**: (5) is on PDF 513 and (7) on PDF 514, with no
  display between them labelled (6). So (1)–(5) are `number="yes"`, and (7)–(67) are written by hand with
  `\tag{N}`, so that each shows its printed number. All references to equations are `xref text="custom"`
  with the printed label. There is a comment at the gap.
- Multi-line displays with a label ((24), (45), (60)) carry the `\tag` on their first row, where the page
  prints it.
- The italic statement on PDF 519 ("Das Ritzsche Verfahren konvergiert …") is printed with no heading.
  Under the standing rule it is a `theorem` (trefftz-1928-thm-1), so PreTeXt adds a heading the page
  doesn't have.

## Renumbered divisions

None. The sections are numbered 1–7, as printed.

## For the reviewer to check

1. **(66), PDF 526**: the subscript of the last `p` in `\sum_1^n c_\varrho p_\varrho(x, y)` has no
   visible descender. At 600 dpi it looks like a small round *o*, while the subscript of the `c` beside
   it is a clear ϱ. I read it as ϱ (`p_\varrho`), with a comment in the source. Possibly it is printed
   as *o* (a misprint, or a broken descender). This reading changes the formula, so please check the scan.
2. **ν vs v, throughout**: the normal derivative is written ∂/∂ν. The denominator glyph is pointed at the
   bottom, unlike the rounded italic *v* used for the functions v, v_n (compare ∂v/∂ν on PDF 526). I
   wrote `\nu`, following the conventions' v/ν rule.
3. **"N(+1)" on PDF 518** (after (31)): the first N is printed upright and the second italic. Both are
   written `N`, with a comment.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 509: "Math. A nalen": one n of "Annalen" is missing from the print. Written "Annalen".
- PDF 517: "Der. kleine Kreis": a dot after "Der", taken for a speck and left out.
- PDF 517: "konkurrenzfähjge": a broken i. Written "konkurrenzfähige".
- PDF 522: "Damit ist." / "ist,": the mark looks like a full stop with a faint tail. Read as a comma,
  as the sentence needs.
- PDF 525: in "∂u/∂ν = g(s)", a speck on the equals sign makes it look like ∓. Read as =.
- PDF 515: "kann.." in the OCR is one full stop on the page.

## Looks wrong in the original (kept as printed)

- No equation (6) (see Numbering).
- PDF 525: the self-citation's title is printed "Ein Gegenstück zum Ritzschen **Verfaren**". Kept, with a
  comment.
- PDF 523–524: the coefficients of (56) are λ_ϱ, but (60) and the sentence after it speak of c_ϱ
  ("die Koeffizienten c_ϱ nach Gleichung (50)"). Kept as printed.
- PDF 515: the two Nebenprobleme are both written N(v) (with +v and −v). Kept.

## Other judgments

- Sloped Greek capitals Δ, Ω are written `\Delta`, `\Omega` (conventions: plain capitals). ε is
  `\varepsilon`, ϱ is `\varrho`, ≦ is `\leqq` (conventions).
- "grad" is upright on the page: `\operatorname{grad}`, with `\operatorname{grad}^2` for grad².
- G(xy, ξη) is printed with no comma inside each pair and is kept so: `G(xy, \xi\eta)`.
- Spaced run-in words "Das Verfahren von Ritz." (PDF 510) and "Gemischte Randbedingungen." (PDF 525)
  are `<em>` words of their paragraphs. "Mechanische Betrachtung. —" (PDF 511) is set in ordinary
  spacing and left plain.
- The citations in the introduction (in square brackets in the text, PDF 509) and the self-citation
  (PDF 525) are marked up with `articletitle` and `pubtitle`. The volume number 97 is bold on the page;
  I wrote it as plain text, as the conventions treat the parts of a reference. The congress
  proceedings ("Verhandlungen des zweiten internationalen Kongresses für technische Mechanik, Zürich
  1926") are a `pubtitle`. None of the cited works is in this book, so there are no XREF comments.
- Signature mark "33*" and the foot line "Mathematische Annalen. 100 / 33" are omitted (PDF 519, 521).
- Words hyphenated at line ends are joined (Variationsrechnung, Ritzschen, Existenzbeweis, …). The
  hyphen in "Stetigkeits- und Differenzierbarkeitsbedingungen" and "Funktions- oder Ableitungswerte" is
  a suspended hyphen and is kept.

## Conventions to add

- Normal derivative ∂/∂ν: `\nu` (pointed glyph), different from the italic v of functions (trefftz-1928, PDF 516, 526).
- "grad" in formulas: `\operatorname{grad}`, with `\operatorname{grad}^2` for grad² (trefftz-1928).
- Spaced (gesperrt) run-in words in prose: `<em>` (trefftz-1928, PDF 510, 525).
