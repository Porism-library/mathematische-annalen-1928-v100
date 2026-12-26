# Notes: szasz-1928

Otto Szász, *Über die Fourierschen Reihen gewisser Funktionenklassen*, printed pages
530–536, PDF 536–542. The entry takes up whole pages: it begins at the head of PDF 536 (the
lower half of that image shows the previous page through the paper, which is not text) and
ends with the date line on PDF 542, which has nothing else on it.

## What was done

- Pass 1: read every page image beside `./scan pagetext 536 542`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/szasz-1928.ptx`. Prose from the OCR, checked line by line against
  zooms. Every formula read from 300–600 dpi zooms (OCR of the mathematics was useless).
  Page comments at the start of each printed page (530–536).
- Pass 3: `./scan validate`: clean, every reference has its target.

Display count per page, checked against the file (display lines):
536: 4 · 537: 8 (+2 in fn. 3, set inline) · 538: 10 (incl. the 3 lines of (3)) · 539: 10 (incl. 2-line display before (4)) · 540: 7 · 541: 10 · 542: 3.

## Judgments for the reviewer

1. **The earlier theorem on PDF 536** ("Es sei λ > 0, 0 < α < 1 und (L) …, dann ist die Reihe … konvergent; dagegen …") is
   printed in the page's ordinary upright type, as part of the text, after "Vor einigen Jahren hatte ich den Satz bewiesen¹)".
   It is not set as a theorem (no heading, no italics), so it is a paragraph
   (`szasz-1928-satz-alt`), not a `theorem`. A `theorem` there would also take number 1, so that
   Satz 1 and Satz 2 would print as 2 and 3 (the porism xsl shows only Roman-numeral
   titles as numbers). Please confirm.
2. **Korollar zu Satz 2** (PDF 540) and **Zusatz** (PDF 541) are both `corollary`
   (Zusatz as in hartogs-1928). Neither is numbered on the page. The build numbers them 3 and 4 and shows "Korollar".
   The Korollar has the title "zu Satz 2". The word "Zusatz" survives only in the final reference
   "der <xref>Zusatz</xref> bewiesen". Both statements are printed upright, and no "Beweis" heading is printed,
   so the arguments after them are plain paragraphs ending in "Qu. e. d." as printed.
3. **Footnote marks on displays**: fn. 2 is printed at the end of display (2) and fn. 8 at the end of (L').
   Each `fn` is placed immediately after its display, with a comment (as in gotzky-1928).
4. **Displays in fn. 3** (PDF 537): two displayed formulas, set inline (no display allowed in a footnote), with a comment.
5. **Labels (Lp), (2p)**: printed with an upright p on the baseline, so they are written `\tag{Lp}`, `\tag{2p}`. In the
   text they are referred to as "(Lp)", and once in fn. 1 as "(vgl. Lp)" without brackets.
6. **(3)** (PDF 538): a display of three lines, with the label level with the gap between lines 1 and 2.
   `number="yes"` is on line 1.
7. **ϱ subscripts** read on 600 dpi zooms: ϱ₁ (2); ϱ₂ (2p) and again at the end of the proof of Satz 1 on PDF 538
   (where ϱ₅ might be expected; the page prints 2, kept). Then ϱ₃, ϱ₄ (538), ϱ₅, ϱ₆ (539), ϱ₇, ϱ₈, ϱ₉ (541), ϱ₁₀ (542).
8. **"λϱ₉ n^{-2α}"** at the end of the "dann ist" display (PDF 541): the page prints n, not t (zoomed). It is correct as an
   inequality, so it is kept with no comment.
9. **Upper limit n+s** (PDF 541–542): italic s, not ε (600 dpi zoom).

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 536: a speck above the Σ of (1). Ignored.
- PDF 538: in line 2 of (3), the p of the exponent's denominator "p − 1" is broken (it looks like a reversed c). Read as p.
- PDF 540: a centred-dot speck before "Σ|c_ν|^k" in the Korollar, and one after "αp > 1" in fn. 5. Omitted.
- PDF 541: "Insbesondere" has a damaged first s. Read as s.
- PDF 536 fn. 1: "Sätze" has a slightly malformed tz. Read "Sätze".

## Looks wrong in the original (kept as printed)

- PDF 537, fn. 3: "laso" for "also" (zoomed; the page prints "laso").
- PDF 542: "(Eingegangen am 17. 7. 1928." has no closing parenthesis (zoomed at 600 dpi).

## Old sign

- PDF 540: "im Falle αp ≠ 1" is printed with the old not-equal sign (= with a vertical stroke). Written `\neq` with a comment,
  as `references/scans.md` says.

## References outside the book

- "Szász, 1, insbes. § 3" (fn. 1) and "Ungleichung (16) meiner Arbeit 1." (PDF 538) point into the 1922 paper
  (Literatur 1). They have `<!-- XREF: ... not in this book -->` comments. The citations themselves are xrefs to the `biblio` items.

## Renumbered divisions

None. § 1 and § 2 are untitled sections, numbered 1 and 2 as printed.

## Conventions to add

- Old not-equal sign (= with a vertical stroke) → `\neq`, with a comment (PDF 540).
- A block printed upright in running text with no heading (an earlier result recalled in prose) is not marked up as a
  theorem. This is a proposal: see judgment 1.

## Not done

- No DOIs looked up (no network).
- No HTML/PDF build (left to the worker and reviewer, as instructed).
