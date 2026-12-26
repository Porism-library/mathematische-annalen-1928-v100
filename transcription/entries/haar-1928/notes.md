# Notes: haar-1928

Alfred Haar, *Über adjungierte Variationsprobleme und adjungierte Extremalflächen*,
printed pages 481–502, PDF 487–508. Written to `source/entries/haar-1928.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images. All mathematics was read from
  zooms (300 dpi, and 450–600 dpi where subscripts, bars or primes were in doubt). Zooms are in
  `zoom/`.
- Pass 3: `./scan validate` is clean and every reference has a target. I counted the displays on
  each page against the file and they agree on every page (PDF 488: 1, 489: 4, 490: 8, 491: 5,
  492: 7, 493: 10, 494: 11, 495: 5, 496: 7, 497: 7, 498: 7, 499: 5, 500: 6, 501: 7, 502: 8,
  503: 9, 504: 8, 505: 6, 506: 6, 507: 11, 508: 1). Footnotes 5 and 6 (PDF 491, 495) contain
  displays as well; these are set inline, as in bergmann-1928 and gruss-1928.
- No new macros. No figures.

## Structure

- The opening up to § 1 is the `introduction`. § 1 and § 2 are `section`s (haar-1928-sec-1, -sec-2).
- The numbered articles 1–12, each with a letter-spaced run-in title, are `subsection`s
  haar-1928-art-1 … art-12. They are numbered straight through both §§ in the original.
- There are six unheaded italic statements, marked `theorem` (standing rule): thm-1 (PDF 493–494),
  thm-2 (498), thm-3 (500), thm-4 (505), thm-5 (505, run in after the heading of art. 11) and
  thm-6 (506). The arguments after them have no "Beweis" heading and stay plain paragraphs.
- Italic clauses that open with "D. h." / "d. h." and run on in the prose (PDF 495, 498, 499, 502)
  are `<em>` in the paragraph, not theorems.
- The closing line "(Eingegangen am 14. 12. 1927.)" is a plain paragraph at the end of art. 12.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | section 1 | haar-1928-sec-1 |
| § 2 | section 2 | haar-1928-sec-2 |
| 1. | subsection 1.1 | haar-1928-art-1 |
| 2. | 1.2 | haar-1928-art-2 |
| 3. | 1.3 | haar-1928-art-3 |
| 4. | 1.4 | haar-1928-art-4 |
| 5. | 1.5 | haar-1928-art-5 |
| 6. | 2.1 | haar-1928-art-6 |
| 7. | 2.2 | haar-1928-art-7 |
| 8. | 2.3 | haar-1928-art-8 |
| 9. | 2.4 | haar-1928-art-9 |
| 10. | 2.5 | haar-1928-art-10 |
| 11. | 2.6 | haar-1928-art-11 |
| 12. | 2.7 | haar-1928-art-12 |

Each in-text reference ("in 2.", "Nr. 7", "in 11.") is an `xref` with the printed number as
custom text.

## Equation numbering

- The first occurrences of (1)–(22) form an unbroken run, so they are `number="yes"`.
- Everything else has a hand `\tag`: repeated labels, (3′), (6′), (13′), the Roman labels (I), (II),
  (III), (IV), and the barred labels. Barred labels are written with math inside the tag:
  `\tag{$\bar{2}$}`, `\tag{$\overline{13}$}`, `\tag{$\overline{\mathrm{III}}$}`. **A reviewer
  should check that these labels render in both HTML and PDF.** References to them are
  `xref text="custom"` with `<m>` in the link text, which validates.
- (9) is used for two different displays: p = f f̄_p̄ on PDF 493 and f̄_p̄ = p/f on PDF 494. Both are
  kept as printed; the second is tagged (9).
- (4) on PDF 498 restates (4) of PDF 492 with all three equations. It is tagged (4).
- (1) is printed three times (PDF 488, 489, 494). The first is numbered. References after § 1 go to
  the restatement on PDF 494 (`eq-1-c`).
- Distinct labels: (1̄) on PDF 494 has an Arabic 1 with a bar (the f̄ problem). (Ī) on PDF 497–498
  has a Roman I with a bar (the F̄ problem). They are kept apart.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 491, the computation of p̄₁: the second row of the first determinant after "=" reads
  "η_v ξ_v". At 600 dpi the second letter is clearly ξ (three stacked curves) where ζ_v is meant.
  Kept, with a comment.
- PDF 499, the Laplace identity: the last term in the squared parenthesis is "c² F_{p₃} dη"
  where dζ is meant (600 dpi). Kept, with a comment.
- PDF 498, (III) restated: the subscripts of F carry bars (F with subscript p̄₃, p̄₂, …). On
  PDF 491 and 496 they do not. Confirmed at 600 dpi and kept, with a comment.
- PDF 501: "die Vorzeichen von λ₁, λ̄₂, λ̄₃". The first λ has no bar and the other two do (600 dpi).
  Kept. It may be intended. In either case the text is as printed.
- PDF 507: "wie in 9." (and "wie in 9" a few lines below). Isothermal parameters are introduced in
  10. The references are kept as printed and linked to art. 9. Similarly, on PDF 506 "(nach den
  Ergebnissen in 1.)" is linked to art. 1.

## Judgments for a reviewer

- PDF 490, 491, 497, 506: in the determinants of the Euler-Lagrange relations, (II), (II̅) and the
  final system of art. 11, the subscripts of F_{p_i} are at the limit of the scan, even at 600 dpi.
  I read them from the visible shapes (the digit 1 is thin and distinct), together with the pattern
  ξ̄_u = |η_u ζ_u; F_{p₂} F_{p₃}|, η̄_u = |ζ_u ξ_u; F_{p₃} F_{p₁}|, ζ̄_u = |ξ_u η_u; F_{p₁} F_{p₂}|. The
  same applies to (III) (PDF 491). Comments in the file mark these places.
- Barred ζ̄ in this type looks much like ξ̄. Each one was decided by the definitions (ξ̄, η̄, ζ̄ in
  that order) and, where possible, by shape at 600 dpi: on PDF 499 the last term a²b² dζ̄² is a
  single curve, unlike the first term's ξ̄.
- PDF 500, d s̄²: the bar over the third F̄ in the denominators cannot be told apart from the fraction
  rule above it. Read as F̄, like the other two (faint mark).
- PDF 500, the "rechtsstehende quadratische Form": the first + inside the parenthesis has a speck
  under it and looks like ÷. Read as + (faint mark).
- PDF 501 (17̄) and PDF 507 (Ē*): some bars over λ̄ and ζ̄ are faint. At 600 dpi each shows a trace
  of a bar, so all are written barred.
- PDF 501 (15): the radical's bar stops after the first fraction, so p_i/F_{p_i} stands outside the
  root. This agrees with the definition of ds² on PDF 500.
- PDF 501, "F² √(1/F⁴)": the radical covers the whole fraction.
- PDF 493 (10): the old not-equal sign (two bars crossed by a vertical stroke) is written `\neq`,
  as in ackermann-1928, behr-1928 and bergmann-1928.
- PDF 495, footnote 6: the u of "aufgebaut" is broken in the print (OCR "a:fgebaut"). Transcribed
  as "aufgebaut".
- PDF 496 and 507: "Komponiert man …" is printed as such (not "Kombiniert").
- PDF 488, footnote 2: "Comptes Rendus 1853, p. 532". The OCR's "1858, p. 582" is wrong, as the
  zoom shows.
- PDF 500: a label "(15" at the right edge of the page image belongs to the facing page (501),
  which shows through at the edge of the scan. It is not transcribed.

## Conventions to add

- **θ / ϑ**: Haar prints a closed theta (an oval with a cross-bar) in θ(α, β) (PDF 503). It is
  written `\theta`. The book's rule names only the looped ϑ, so it should allow both forms, each
  as printed.
- **Barred and primed equation labels**: `\tag{3'}` for a prime. For a bar, `\tag{$\bar{2}$}` on a
  single character and `\tag{$\overline{13}$}`, `\tag{$\overline{\mathrm{III}}$}` on several.
  References are `xref text="custom"` with `(<m>\bar{2}</m>)`.
- **Old not-equal sign**: =|= is written `\neq`. Three other entries already do this, but the
  rule is not yet in `conventions.md`.
