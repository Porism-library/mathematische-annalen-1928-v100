# Notes: van-der-corput-1928 (Berichtigung, printed p. [480], PDF 486)

## What was done
- One page, PDF 486, the whole entry (from the heading "Berichtigung" to the signature; the next entry, haar-1928, begins on PDF 487).
- Prose from the OCR checked against zooms; every formula read from 600–1200 dpi zooms.
- `./scan validate`: clean; every reference has its target.

## Readings a reviewer should check (all PDF 486)
1. **Fraction exponents, S. 706, Z. 11 (Teilerproblem) and Z. 11 (Kreisproblem):** transcribed `Ω^{-1/2}` statt `Ω^{-3/2}` in both places. Numerators 1 and 3 are clear; the denominators are a few blurred pixels at this scan's resolution and read as 2. (The reading fits the other corrections, which each raise the exponent of Ω by 1, but that was not used to decide it.) Comments in the source mark both places.
2. **`c_{36}`, Kreisproblem, S. 729, Z. 3:** the second digit of the subscript reads as 6 but could be 8. The constant in `statt c_9 q Ω^{-2τ}` reads as 9.
3. **τ:** the letter in `τ > log q/(2 log 2)` and in every exponent `2τ` is the curled-stem τ described in the conventions (the OCR read it as "x"/"r"); written `\tau` throughout.
4. **`a^{-τ}·a^{-τ}`** in both displays: the two factors look identical on the zoom (same letter, same exponent) and are transcribed so.
5. **S. 708 subscripts:** `n > Ω^2` statt `n > ω^2` (capital Ω, then lower-case ω), both with `n`.
6. **The S. 705 display uses `<`, display (21) uses `≦`** (`\leqq`); each read on a zoom. In the sum's subscript of the first display, `2^lΩ < a ≦ 2^{l+1}Ω`.

## Judgments
- Title: kept as the placeholder gives it (heading line plus the "zu den Arbeiten" lines, which are one title on the page).
- Byline: the page has none under the heading. The signature at the foot ("J. G. van der Corput. L. W. Nieland.") is given as the two `<author>` elements and is not printed again at the end (a comment says so).
- Page comment `<!-- page [480] (PDF 486) -->` in brackets, because the page prints no number.
- "Zum Teilerproblem." / "Zum Kreisproblem." (bold, spaced): `paragraphs` with titles.
- Each erratum line ("S. 703, Z. 5 v. u. lies … statt …") is a text line with formulas in it, not a centred display, so each is its own `p` with inline math. Inline sums keep their limits below (`\sum\limits`), as printed. The two centred formulas (the S. 705 replacement and (21)) are `md`; the page has 2 displays and the file has 2.
- (21) is the equation number of the corrected paper, written as `\tag{21}`, not `number="yes"`.
- Italic words (lies, statt, und, ersetze man durch, the sentence "Schließlich ändere man noch die folgenden Druckfehler:") are `<em>`.
- Equation numbers (20)–(23) and page/line references point into Math. Annalen 98, which is outside this book: plain text with `XREF: … not in this book` comments.

## Looks wrong in the original (kept as printed)
- "Anderungen" is printed without an umlaut on the capital (600 dpi zoom); the typeface apparently has no capital Ä. "Übergang" on the same page has its umlaut. Kept, with a comment.
- "lies |z| statt z|." is the erratum itself (a misprint in the corrected paper), not a misprint here.

## Renumbered divisions
None.

## Conventions to add
- An unnumbered page gets its page comment with the number in brackets: `<!-- page [480] (PDF 486) -->`.
