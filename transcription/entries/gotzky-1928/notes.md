# Notes: gotzky-1928

Fritz Götzky, *Über eine zahlentheoretische Anwendung von Modulfunktionen zweier
Veränderlicher*, printed pages 411–437, PDF 417–443. File: `source/entries/gotzky-1928.ptx`.

## What was done

- Pass 1: read the OCR of PDF 417–443 and every page image; wrote `manifest.md` (divisions,
  theorem blocks, equations (1)–(47), footnotes 1)–20), notation).
- Pass 2: transcribed page by page. Prose is from the OCR, checked against zooms of the page;
  every formula was read from zooms at 300–800 dpi. Page comments `<!-- page N (PDF M) -->`
  mark each printed page.
- Displays counted page by page against the scan: every display on PDF 418–443 is an `md` in
  the file (where two numbered displays sit one under the other, e.g. (6)/(7), (14)/(15),
  (31)/(32), they are two `mrow`s of one `md`).
- Pass 3: `./scan validate` is clean and reports that every reference has a target. No HTML or
  PDF build (left to the worker and reviewer).
- No macros were added to `source/main.ptx`. No figures.
- Stray files: three empty 2×2 px zooms (`zoom/dummy.png`, `zoom/x.png`, `zoom/y.png`) were
  made by mistake and can be deleted; they are not used.

## For the reviewer to check

1. **Theorem numbering (needs a house decision).** The article numbers Satz (1–4) and
   Hilfssatz (1–10) on *separate* counters, plus Satz I (Roman, title "I", shown as "I" by
   the house XSL). PreTeXt has one block counter, so the PDF/HTML numbers are 1–14 in order
   (Satz 1 = 1, Hilfssatz 1–4 = 2–5, Satz 2 = 6, Satz 3 = 7, Hilfssatz 5–10 = 8–13,
   Satz 4 = 14). Each block has its printed label in an `<!-- Original: ... -->` comment. In
   the text, every reference keeps its printed words and number as a custom-text `xref`
   ("Hilfssatz <xref text="custom">3</xref>"), so the running text reads as printed, but the
   number in the text then differs from the heading PreTeXt prints. The house XSL's Roman-numeral
   label mechanism does not cover Arabic labels on a second counter. See "Conventions to add".
2. **α versus a, PDF 431 (19) and PDF 432.** In the exponent of (19), "(ν + α/2)²", and in
   the theta series on PDF 432 ("α²τ", "(ατ + β)"), the small letter looks like a closed-bowl
   *a* at every zoom tried (up to 1200 dpi, too blurred to settle). Transcribed as α, because
   α and β are the quantities defined by (20) just below and the same small glyph appears in
   "(ατ + β)" beside β. Please check.
3. **ζ_k subscript, PDF 437–438.** The subscript of ζ in ζ_k(2 + 2k), ζ_k(s), ζ_k(2) could be
   the bold field letter **k** or the italic exponent k (the scan is bold throughout).
   Written plain `\zeta_k`.
4. **Exponent b, PDF 434.** In "(−1)^{b(n₁+n₂)}" the first letter looks like δ at low zoom;
   at 600 dpi it is b (defined just above: β = bα′, b = 0 oder 1).
5. **7/5 in (1 − 7/5·p⁵)⁻¹, PDF 435.** The denominator of the small fraction is read as 5
   (it could be 8 at a glance); 5 is what the zoom shows and agrees with the series ratio.
6. **Group 𝔖_ν, PDF 423.** "die aus S und S_ε erzeugbare Gruppe 𝔖_ν": the letter has the
   same open S-shape as the point set 𝔖 in the same sentence, with a subscript ν. Kept as 𝔖_ν.
7. **|N(μ)| on PDF 438** (value at k = 0): the page prints N(μ), not N(ν) as in (26). Read at
   800 dpi; kept as printed, without comment, since it may be right.
8. **Footnotes on displays and headings.**
   - Marks printed at the end of a display: footnotes 5 (αδ − βγ = 1), 10 ((12)), 12 (u, v
     display, PDF 428), 13 ((21)), 17 ((27)), 20 ((45)). Each `fn` stands right after the
     `md`, with a comment saying where the mark is printed.
   - Footnote 9 is on the heading "Satz 2"; it hangs on the first words of the statement.
   - Footnote 4: the mark is printed inside the closing quotation mark of the Hecke title;
     PreTeXt allows no `fn` inside `q`, so it follows the `q`.
   - Footnote 19 is cited four times (PDF 441 twice, 442 twice): the `fn` is at the first mark,
     the later marks are `xref`s to it printing "19)".
   - Footnotes 19 and 20 each contain a display; PreTeXt allows no `md` inside `fn`, so these
     are inline `m` with a comment.
9. **Hilfssatz 5 (PDF 430)** has no "Beweis." heading; the next sentence "Der Beweis dieses
   Satzes ergibt sich ..." (the word letter-spaced) is a plain paragraph, not a `proof`.
10. **"Satz 1" statement (PDF 420)** is set upright in the original (Satz I is italic);
    PreTeXt will italicize it.
11. **Reader's pencil mark** under "u₂ε" in the first display of PDF 438: not transcribed.
12. **Spaced words.** "Bieber" in the closing place line and "Beweis" inside the sentence on
    PDF 430 are letter-spaced; written as plain words.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 424: "Nach Hilfssstz 2" — `<!-- As printed -->` comment.
- PDF 428: "äquivalent sein. wenn sie beide ..." (full stop mid-sentence) — comment.
- PDF 433: "gleichzeitg" — comment.
- PDF 433, (23): first sum's lower limit printed "m = +∞" — comment.
- PDF 438: integral with denominator printed "(t + v)₂" (exponent set low) — comment.

Not misprints (OCR only): "hr+"→"hat" (PDF 417, damaged letters), "Idealieiler", "beirägt",
"12-jache", "Moduljunktion", "angewardtes", "leiont", "isċ" (broken t, PDF 429), "Beweie".

## Faint or broken marks (sensible reading kept)

- PDF 424: "denn s̍₁₁s′₁₁": a speck on the first s, read s₁₁.
- PDF 440: "hervorgeht," — the comma is broken.

## Renumbered divisions

None. §§ 1–7 are sections 1–7.

## Conventions to add

- **Separately numbered Satz / Hilfssatz in a journal article** (see item 1): Arabic labels
  on a second counter cannot be kept by the current XSL. Here: one PreTeXt counter, printed
  labels in comments, and references written as custom-text `xref`s with the printed
  number. The book may want a rule (or an XSL extension like the Roman-numeral one).
- **Field letter k in k(√5)** is bold italic: written `\boldsymbol{k}`.
- **Total positivity** "μ ≻ 0" (curved sign): `\succ`.
- **≢ printed as ≡ with a stroke**: `\not\equiv`; **≠ printed as + with a slash**: `\neq`.
- **Imaginary part** ℑ (Fraktur J): `\Im`, the counterpart of the existing `\Re` rule.
- **Spur S** (italic S, same glyph as the substitution S): plain `S`.
- **A footnote mark on a display or inside quotation marks**: the `fn` follows the `md` /
  the `q`, with a comment.

## Effort

One session: pass 1 about 15 %, pass 2 about 80 % (27 dense pages, ~200 zooms), pass 3 and
notes the rest.
