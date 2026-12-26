# Notes: nagy-1928-2

Julius v. Sz. Nagy, "Über die Züge der ebenen Kurven vom Maximal-Klassenindex",
printed pages 179–187, PDF 185–193. The whole article, from its heading on PDF 185 to the
date of receipt on PDF 193 (the next article, szego-1928, begins on a new page, PDF 194).

## What was done

- Pass 1: read every page image beside `./scan pagetext 185 193`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/nagy-1928-2.ptx`. Prose from the OCR checked against the page
  images and zooms; every formula read from 300 dpi zooms, doubtful glyphs at 600 dpi.
  Page comments for printed pages 179–187.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents: 7 sections (printed 1–7; PreTeXt numbers them the same way), 22 numbered theorems
(Satz I–XXII, each a `theorem` with the bare numeral as `title`), 3 unnumbered italic theorem
statements in § 1, 2 footnotes, 14 displays (none numbered), no figures, no bibliography.
Displays per page, checked against the scan: PDF 185: 2, 186–188: 0, 189: 3, 190: 5,
191: 1, 192: 2, 193: 1.

No macros added. Nothing in `main.ptx` changed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 189 (p. 183), § 4: "von `n_{nj} = i_h + i_j + 2`-ter Klasse". The first subscript is an n
  with no ascender, unlike the h of `i_h` beside it; the display below has `n_{hj}`.
- PDF 190 (p. 184), § 5, first sentence: "Zerfällt die Kurve C vom Maximal-Klassenindex
  C_1, C_2, …, C_k und …" has no "in" before the list.
- PDF 190 (p. 184), second line of the last display: `t_{hj} = t_h + t_i + \bar t_{hj}`; and in
  the sentence after it, "der Kurven C_h und C_i ist". In both places the subscript is short with
  no descender, while `t_j` and `C_j` in the same lines have a clear descender. The sense requires
  j. **Reviewer:** check whether these are the printer's i or a j whose descender failed to print.
- PDF 192 (p. 186), § 6: "eine reduzible Kurve `u_1 + n_{23}`-ter Klasse". The first letter is
  open at the top like a u, unlike the n of `n_{23}` beside it; the sense requires `n_1`.
  **Reviewer:** possibly a turned or damaged n; kept as u.

## Judgments for the reviewer

- **Not-equal sign** (PDF 188 twice, 189, 191): the old sign (= crossed by a vertical stroke) is
  worn here into something like a heavy +. On a 600 dpi zoom of PDF 188 its horizontal bar is
  clearly heavier than that of the true + in "+ n_k" a line below. The sense ("h ≠ j", "m ≠ h,
  m ≠ j", "l ≠ h") agrees, so it is `\neq`, with a comment. Other entries do the same (bergmann,
  csillag, haar, hopf).
- **Preview statements** (PDF 186): the three italic statements that close § 1 (the results of
  Satz V, XI, XIII, in other words) have no heading. They are untitled `theorem`s, following
  the standing rule, so PreTeXt prints a heading the page does not.
- **Upright words inside italic statements**: Satz I "(vom Maximal-Klassenindex und)" (PDF 186)
  and Satz XIV "(und von der eventuellen einzigen Wendetangente des einen Zuges)" (PDF 191) are
  printed upright in the italic statement. They are written as `em`, which PreTeXt sets upright
  inside a theorem.
- **Footnote 1** (PDF 185) puts two paper titles inside one pair of quotation marks:
  „Über Kurven vom Maximal-Klassenindex. Über Kurven vom Maximalindex“. They are written as one
  `q` holding two `articletitle`s, because the convention (quotes inside the title element)
  cannot be followed when one pair of quotes spans two titles. "Vgl. § 21, Math. Annalen 89"
  points outside the book and has an XREF comment saying so.
- **Footnote 2** (PDF 185) cites the preceding article of this volume. The page number "164"
  (that article's first page) is an `xref` to `nagy-1928`.
- **Dots**: `\ldots` in comma lists and `\cdots` between + signs, as the page sets them
  (baseline vs. centred).
- "Sätze I—XVII" (PDF 193): two `xref`s joined by `<ndash/>`.
- In "i_1 i_2" (preview 2, PDF 186), "m_1 m_2" (Satz XXII, PDF 193) and "(i_h+1) i_h" (PDF 189,
  second display) no multiplication dot is printed. Elsewhere one is printed and is kept
  ("i_h · i_j", "(i_h+1)·i_h" in the first display).
- Satz III (PDF 187) prints "vom Geschlecht 0" without the final e, where the entry otherwise
  writes "Geschlechte". This matches the page.

## Faint marks (sensible reading kept, with a comment where there is one)

- PDF 185: "größte" has its last letters worn.
- PDF 187: "Anzahl" is printed with a broken l (OCR "Anzah!").
- PDF 191: "wird" in Satz XIV has a broken r ("wi d").
- PDF 186 and elsewhere: "Maximal-Klassen-" / "index" at a line end is joined to
  "Maximal-Klassenindex", the entry's own spelling. "be-" / "steht" (PDF 193) and "zer-" /
  "teilt" (PDF 186) are joined as well.

## Renumbered divisions

None.

## Conventions to add

- **Old not-equal sign**: the sign = crossed by a vertical stroke, often worn until it looks
  like a heavy +, is written `\neq`, with a comment. Several entries already do this.
