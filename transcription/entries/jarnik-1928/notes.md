# Notes: jarnik-1928

V. Jarník, *Über Gitterpunkte in mehrdimensionalen Ellipsoiden*, printed pages 699–721,
PDF 705–727. Starts at the article heading on PDF 705. Ends with the date line and "(Eingegangen
am 22. 11. 1927.)" on PDF 727. PDF 727 is otherwise empty, so nothing of behr-1928 is on it.

## What was done

- Pass 1: read each page image with the OCR text, then zoomed every paragraph and display
  (most at 286–300 dpi, dense places at 500–1200 dpi). Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/jarnik-1928.ptx`. Prose comes from the OCR, checked against the
  zooms. All mathematics is read from the zooms. Page comments `<!-- page N (PDF M) -->` sit at
  each printed page start (printed = PDF − 6). I added no macros.
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays were counted
  page by page against the scan: every display on PDF 705–727 is an `md`.

Structure: §§ 1–8 are sections 1–8 with their printed titles, so no division is renumbered.
Hilfssatz 1–7 are `lemma` and Satz 1–5 are `theorem`. Equations (1)–(26) are `number="yes"`,
one run, as printed. There are 20 footnotes. The entry has no figures and no tables.

## For the reviewer to check

1. **Two block series on one counter (PDF 709–725).** As in gotzky-1928, PreTeXt numbers the
   Hilfssätze and Sätze 1–12 in order. The printed labels are in `Original` comments. Every
   reference in the text is written "Satz <xref text=custom>3</xref>" or "Hilfssatz <xref
   text=custom>4</xref>", so the text shows the printed number, but the headings PreTeXt prints
   will not match it. This needs the same house decision gotzky-1928 asked for.
2. **log³ in the introduction (PDF 706).** Item 1 of the summary, for r = 4, prints
   O(x^{r/2−1} log^? x). Zoomed at 1200 dpi the exponent looks like a 3, not the flat-based 2 of
   (3) on the same page. Satz 1 (PDF 714) and its proof give log² x. I kept it **as printed (3)**,
   with a comment. Please confirm the glyph.
3. **Detached proofs (PDF 718, 723).** "Beweis des Hilfssatzes 6." comes after Satz 2, and
   "Beweis des Hilfssatzes 7." comes after Satz 3. Each is a section-level
   `<proof ref="...">` pointing to its lemma. It validates.
4. **Footnote on a heading (PDF 711).** Footnote 11 is on "Hilfssatz 3". It hangs on the first
   words of the statement ("Es sei"), with a comment.
5. **Footnotes on display (1) (PDF 705).** Marks 1) and 2) are printed after the two formulas
   of (1). Both `fn` follow the `md`, with a comment.
6. **Tiny exponent subscripts (PDF 717, first display; also the 𝔐 displays on 717–718 and
   𝔐̄ on 720).** The subscripts in sums like n₂+n₃+…+n_σ and m₁+m₂+…+m_σ cannot be read at
   600 dpi. I wrote them as the definitions require (the h_j, k_j counts from (17), (18)), with a
   comment on PDF 717. Please compare with the scan.
7. **α versus a in the exponents of (8) (PDF 711).** The small letter in "m_j² α_j" in the
   exponents looks open on the right at 800 dpi, so I read it as α, as in the denominators of the
   same display. The cube's a ("drei Zahlen C, D, a", § 4), the Hölder a_ν (PDF 723) and
   a_{μ,ν}, a_n (§ 1, § 2) are Latin a.
8. **u_{i,k} (PDF 724, 726).** The first subscript in "ganzzahlige Werte von u_{i,k}" is a short
   letter. I read it as i (1000 dpi); it could be l.
9. **θ, not ϑ.** The theta function here is a closed θ (PDF 708, 600 dpi), not the looped
   ϑ that conventions.md names for theta. I wrote `\theta`. See "Conventions to add".
10. **𝔪 for measure (PDF 716, 717).** "m M(h;k;n;ϱ)", in (19) and in footnote 15, uses a
    measure sign that looks like a Fraktur m. I wrote it `\mathfrak{m}`.
11. **𝔔 (PDF 717).** The quantity "= 𝔔" and the bound "𝔔/𝔐" use a Fraktur capital, read as
    𝔔 (`\mathfrak{Q}`).
12. **Krazer's year (PDF 713, fn. 13).** The last digit of "1903" could be 8 in this type. I
    wrote 1903.
13. **Summary item "1. P_Q(x) = o(…)" (PDF 706).** It stands on its own line after the item
    number, set left like running text, not centred. I wrote it inline. The other summary
    formulas are centred and are displays.
14. **Braced displays.** (8), (12), (25) and (26) are groups of lines under one left brace with
    one label. Each is a single numbered `mrow` holding `\left\{\begin{aligned}…\end{aligned}\right.`.
15. **h ≷ 0 (PDF 713).** I wrote `\gtrless`. The half-open intervals ⟨a, b) are written
    `\langle … )`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 709: "|x − Σ m_j² α_j|" is printed without its opening bar, so I wrote `x - \sum … |`
  with an `As printed` comment.
- PDF 712: in the second integral of the last display the exponent reads "x(1/x + t)", with a
  gap where the i should be (800 dpi). Kept with an `As printed` comment.
- PDF 717: "höchsten" for "höchstens" (600 dpi). Kept, with a comment.
- PDF 707: summary item 3 prints "β_i > 0" where items 4 and 5 have β_j. Kept, with a comment.
- PDF 706: log³ (see item 2 above).

Not misprints (OCR only): "Ellipsoidec", "rationsler", "verbessern", "Lebeaguesche",
"Walfiez", "Ellipeoiden", "Genersl", "Traote", "unterschiedalos", "Hilissatz", "derjeuigen",
"mehrdimensionslen", "Gissuile …" (running heads, not transcribed).

## Faint or broken marks (sensible reading kept, with comments)

- PDF 705, fn. 3: the l of "mehrdimensionalen" in Petersson's title is broken and looks like i.
- PDF 707, (5): several exponents 2 are broken (they look like "b", "|2", "2]"). I read them all
  as 2, as in the same form on PDF 718.
- PDF 710: a stray "[" before y in "der y ≦ x_n". Read as "der y".
- PDF 717: the first ϱ of "ϱ₀ = ϱ₀(…)" is broken.
- PDF 720: the upper limit of the first product in 𝔐̄ is broken. Read as σ.
- PDF 722: the r of r_j in the last product exponent is broken.
- PDF 723: a dot before the final full stop of Q(u) in Satz 3. Not transcribed.

## References

- Within the entry: § references use `§ <xref text="custom">N</xref>`, and "§ 3—6" is written
  as two custom xrefs joined by `<ndash/>`. Equations are plain xrefs. "loc. cit. 3)" is a
  custom xref to footnote 3.
- Outside the book: "Petersson, loc. cit. 3), § 2" (fn. 11) refers to Petersson's own § 2, so
  it is left as plain text. No other references point into other entries.

## Renumbered divisions

None. §§ 1–8 are sections 1–8.

## Conventions to add

- **θ (closed) as well as ϑ.** Jarník's theta function is a closed θ, written `\theta`.
  conventions.md names only the looped ϑ (PDF 340). Proposed rule: write the form each entry
  prints.
- **ϱ (curly rho)**: `\varrho` (PDF 716–720).
- **Measure sign 𝔪 M**: `\mathfrak{m}`.
- **Half-open interval ⟨a, b)**: `\langle a, b)`.
- **h ≷ 0**: `\gtrless`.
- **Separately numbered Satz / Hilfssatz** (as in gotzky-1928): needs a house rule.

## Not done here

No HTML or PDF build (the worker and reviewer do that).
