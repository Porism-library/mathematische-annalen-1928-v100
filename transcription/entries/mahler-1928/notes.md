# Notes: mahler-1928, "Über einen Satz von Mellin" (Kurt Mahler)

Printed pages 384–398, PDF 390–404. The article fills its pages, from the title at the top of
PDF 390 to the date of receipt on PDF 404. No neighbouring entry shares a page.

## What was done

- Pass 1: I looked at every page image, read the OCR (`./scan pagetext 390 404`) and wrote
  `manifest.md`.
- Pass 2: I wrote `source/entries/mahler-1928.ptx`. The prose comes from the OCR, checked
  against zooms. Every formula was read from zooms (300 dpi, and 600–900 dpi wherever a
  sign or a subscript was in doubt).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan, PDF 390–404: 3, 11, 9, 11, 9, 10, 11,
  11, 10, 9, 10, 13, 12, 11, 7. The file has the same number on each page.

## Structure

- The unheaded opening text is in an `introduction`.
- Kapitel I. and Kapitel II. are `section`s with empty titles. Kapitel I has two untitled
  parts, I. and II., which are `subsection`s with empty titles.
- The articles 1.–19. are numbered straight through both chapters. Each is a `paragraphs`
  whose `title` is the bare printed number (`mahler-1928-art-N`), so a reader sees the
  printed numbers. The one reference to an article ("in 4.", PDF 394) is an `xref` with
  custom text.
- Satz I and Satz II are `theorem`s titled "I" and "II", placed right after articles 12
  and 19, which introduce them. The reference "Satz I" (PDF 401) is an `xref`.
- The dateline "Krefeld, den 29. März 1927." and "(Eingegangen am 11. 11. 1927.)" are plain
  paragraphs at the end of Kapitel II, as in the other entries. "Krefeld" is letter-spaced
  in print; I kept it plain, since this is a dateline and not emphasis.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Kapitel I. | section 1 | `mahler-1928-kap-1` |
| I. (in Kapitel I) | subsection 1.1 | `mahler-1928-kap-1-teil-1` |
| II. (in Kapitel I) | subsection 1.2 | `mahler-1928-kap-1-teil-2` |
| Kapitel II. | section 2 | `mahler-1928-kap-2` |

The text cites the chapters only in words ("im ersten Kapitel", "des vorigen Kapitels"),
never by number, so no reference needed an xref.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 391: "Sie zerfallen folgendermaßen im homogene Bestandteile": "im" for "in".
- PDF 391: `|v r(x)| ≧ c_4 für v ≧ v_0`. The sense needs ≦; 600 dpi shows ≧.
- PDF 393: the first estimate reads "für v ≧ 0" (the others read v ≧ v_0).
- PDF 394: `J_2(s,w) = Σ_0^{k-1} binom(-s, k) M_l(s,w) + N_k(s,w)`: the binomial's lower
  entry is printed k where the sum runs over l (compare PDF 397).
- PDF 396: in the first majorant the exponent is printed `p-1-ms` (s, not σ). This matches the
  integrand, but the majorant written next to it has `mσ`. Read at 900 dpi.
- PDF 397: two strips/half-planes have denominator k instead of m: "(n+p−k)/k < σ_1 ≦ σ ≦ σ_2"
  and "σ > (n+p−k)/k". Elsewhere the same expressions have m.
- PDF 397: "s = 0, −1, … −(l−1)" with no comma before the last term.
- PDF 398: "größer oder gleich … > −l": the sign is printed >.
- PDF 401: "in der Halbebene σ = (n+p−l)/m": printed "=" (700 dpi), where > is meant.
- PDF 403: Satz II, "konvergiert in der Halbebene σ = (n+p)/m": printed "=" (600 dpi), where
  > is meant (Satz I has >).

The formula misprints have `<!-- As printed: ... -->` comments in the source.

## Faint or broken marks (kept at the sensible reading, with a comment in the source)

- PDF 390: "Eule.schen": the r is broken in the print → "Eulerschen".
- PDF 392: a speck before the second absolute-value bar in `|arc(1+τ r(x))| ≦ δ`. Not
  transcribed.
- PDF 393: in `v^{n·mσ}` (the estimate for v ≦ w) the minus sign shows only as a dot → `n-mσ`.
- PDF 394: the lower limit w of the inner integral of M_l is damaged → w.
- PDF 398: the exponent of the middle `O(|t|^k)` in the class-C estimate is broken → k.
- PDF 402: `O(e^{(T−S)|t|})`: the second capital is broken. It reads as S, and the
  argument requires S (J = O(e^{S|t|}) times O(e^{(T−S)|t|}) = O(e^{T|t|})). **A reviewer may
  want to check this one**, PDF 402, about y = 215 px.
- PDF 402: in `J_{l_1…l_p}(s) = Σ binom(−s,h) J^{(h)}…` the first subscript's subscript is
  blurred and could be read as 2. I took it as l_1, as in the line below.
- PDF 402: the final "dx_p" of the J^{(h)} display is cut at the right edge.
- PDF 399: the lower limit 0 of the first integral in Euler's formula is faint (it looks like v).

## Judgments for the reviewer

1. **The end of Satz I and Satz II** (PDF 399 and 404). In both, the italic type ends after
   the residue λ, and the paragraph "In jedem endlichen Streifen … den reellen Wert nimmt."
   is set upright. That paragraph is still the theorem's content: article 12 says "lautet
   das Ergebnis dieses Kapitels", and Satz II repeats the same pattern. So I kept it inside
   the `statement` as a second `p`, with a comment. As a result PreTeXt prints it in italic.
2. **R(·) and J(·)** (PDF 391, 392) for real and imaginary part are printed as plain italic R
   and J in this article, not Fraktur, so they are written `R`, `J`. The book's convention
   ℜ was taken from another article (szego-1928).
3. **ϱ_k** (PDF 400, 402) has the open-tailed form. Written `\varrho`.
4. **The barred multiple integral.** ∫…∫ is printed with a bar over it (with ∞) and under it
   (with 0). Written `\underset{0}{\overset{\infty}{\overline{\underline{\int\cdots\int}}}}`.
   It is read as the integral over the first octant from 0 to ∞.
5. **Not-equal.** The old sign, = with a vertical stroke ("s ≠ 0, −1, −2, …", PDF 398, 401,
   404), is written `\neq` (scans.md).
6. **Klassen A, B, C** (PDF 391): a three-line display with the labels as `\text{A:}` and so on.
   The text cites them in words ("Klasse B"), so they get no ids.
7. **The brace display** on PDF 393 is set as one line followed by an `aligned` block with a
   right brace and "für v ≧ v_0", as printed.
8. The lists in article 11 (PDF 397: "J_1(s,w) eine ganze Funktion; M_l(s,w) …; N_k(s,w) …")
   and in article 16 ("für l ≦ k: …", "für l ≧ k: …", PDF 402) are printed as indented
   lines. They are separate `p`s here.
9. The bold volume numbers in the footnotes (29, 24) are typography and are kept plain, as
   the conventions file says.
10. The display labels in parentheses, such as "(l = 1, 2, …, p)" and "(k = 0, 1, 2, …)", are
   kept inside the displays as conditions. They are not equation numbers.

## Conventions to add

- Real and imaginary part printed as italic R, J (mahler-1928): write `R`, `J`, not `\Re`.
- An old not-equal sign (= with a vertical stroke): `\neq`.
- A barred multiple integral ∫…∫ with ∞ above and 0 below:
  `\underset{0}{\overset{\infty}{\overline{\underline{\int\cdots\int}}}}`.
- Articles numbered straight through several chapters (1.–19.): `paragraphs` titled with the
  bare number, cited by an `xref` with `text="custom"`.
- ϱ (open-tailed rho): `\varrho`.

## Not done here

No HTML or PDF build (that is for the worker and the reviewer). No figures. No macros added.
