# Notes: szego-1928

G. Szegö, *Zur Theorie der schlichten Abbildungen*, printed pages 188–211 (PDF 194–217).
Output: `source/entries/szego-1928.ptx`. `./scan validate` is clean, and every reference has its target.

## What was done

- Pass 1: I read every page image with the OCR text beside it and wrote `manifest.md`.
- Pass 2: I transcribed page by page. The prose comes from the OCR, checked against the page images. All mathematics was read from zooms, at 300 dpi and at 600–1000 dpi for doubtful glyphs. There is a page comment at the start of every printed page (188–211).
- Display count: I counted the displays on each page against the file. They agree on every page, except the four displays that sit inside footnotes 6, 14 and 15 (see below).
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF.

## Structure and judgments for the reviewer

- **Section headings are misnumbered in the print.** The headings read § 1, § 2, **§ 2**, **§ 3**, **§ 4** (PDF 196, 199, 203, 210, 212). The introduction (PDF 195–196) cites the sections as § 2 (class S), § 3 (class S₀), § 4 (the bound for σ) and § 5 (σ₂). PreTeXt numbers the sections 1–5, which matches the introduction's references. Each printed heading is kept in its `<!-- Original: ... -->` comment, with an "As printed" note. The introduction's "§ 2/3/4/5" are `xref`s with `text="custom"`.
- **"§ 1, 1" on PDF 205** points to a calculation that is really in § 2, article 1. It is kept as plain printed text with a comment and is not linked.
- **Numbered articles** ("1.", "2.", ...) inside sections are `paragraphs` whose title is the bare number. The lemmas sit inside the first two of them. In § 2 and § 3, the sentence "Wir dürfen annehmen …" comes before article 1. It is a plain `p`, because a section that has an `introduction` must continue with subsections.
- **Theorems I, II, III, IV and II'** have no heading in the print beyond the numeral. Each is a `theorem` whose title is the bare numeral. III and IV consist of a formula only.
- **Hilfssatz I and Hilfssatz II** are `lemma`s titled "I" and "II".
- **The Rogosinski–Szegö theorem** (PDF 210) is set in italic without a heading. It is a `theorem` with no title.
- **"Bemerkung."** (spaced, PDF 206) is an untitled `remark`. It ends before "2. Für n = 2".
- **Cases "1. A ≧ 4γr" and "2. A < 4γr"** (PDF 214) are each a paragraph that begins "1." or "2." and continues with the display.
- **The case labels a), b)** (PDF 203) form a two-line display, with the labels and "wenn …" set as `\text`.
- **Displays inside footnotes.** Footnotes 6 (PDF 197: (1*) and the Rogosinski inequality), 14 and 15 (PDF 204) contain displays. A footnote holds no display, so they are set inline, with a comment.
- **Footnote marks inside displays.** The marks of footnotes 15 (after (17')), 20 (after ∫J₀² = 1,0777…) and 22 (after (44)) stand at the end of a display. Each footnote is attached right after its display, with a comment.
- **References to footnotes** ("a. a. O. ⁴)") are `xref`s to the footnote, with the custom text "4)".

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| § 1 | section 1 | `szego-1928-sec-1` |
| § 2 (class S) | section 2 | `szego-1928-sec-2` |
| "§ 2" (class S₀; cited as § 3) | section 3 | `szego-1928-sec-3` |
| "§ 3" (E*, bound; cited as § 4) | section 4 | `szego-1928-sec-4` |
| "§ 4" (E*, σ₂; cited as § 5) | section 5 | `szego-1928-sec-5` |

## What looks wrong in the original (kept as printed)

- PDF 203, 210, 212: the section numbers repeat or lag, as described above.
- PDF 197, (1'): there are no absolute-value bars round 1 − z̄₂z₁ in the numerator, nor round z₁ − z₂ in the denominator. The page shows gaps where the denominator's bars would stand, so they may have failed to print. A comment is in the file.
- PDF 201, case b): the denominator inside the last absolute value is printed as 1 − 1/16, where case a) and the line above have 1 − x/16. Kept as printed. It is a valid bound, but the reviewer may want to look.
- PDF 205: "§ 1, 1" should be § 2, 1 (above).
- PDF 214: the line Max u(λ) = u(−A/(4νr)) prints ν where the line above has γ. The glyph has no descender. Kept as `\nu` with a comment.

## Faint or doubtful marks (sensible reading kept, with a comment in the file)

- PDF 195, fn. 2: in "Fußnote 2) auf S. 185" (a footnote of Fejér's paper) the digit is blurred. It reads most like 2.
- PDF 200, 203, 205, 217: this typeface's 3 has a flat top and can look like an 8. I read 3 in each place: "19(3 − 0,1)" (only 3 makes the inequality true), "3/8 x₂" in case a), "63 (A)" in Nevanlinna's volume, and "√(7/3)" in the last σ₂ line. A speck sits over the 3 on PDF 200.
- PDF 203, case b) "x₂²/(2x₂)": the subscripts are blurred. I read 2, which the sum 5x₂/8 requires.
- PDF 207: the η in "|η| ≦ 1" is worn (its descender is faint).
- PDF 210: "sternförmig" has a worn m that looks like "rn".
- PDF 201, 202, 204, 206: the old not-equal sign (= with a vertical stroke, blurred into a "+") is written `\neq`.

## Conventions to add

- ϰ (the curly kappa of Löwner's κ(τ), PDF 202–203) → `\kappa`, the plain form.
- "Max" printed as an operator with a capital M → `\operatorname*{Max}`.
- The old not-equal sign (= with a vertical stroke) → `\neq`.

## Not done

- No HTML or PDF build, as instructed.
