# Notes: ackermann-1928

Wilhelm Ackermann, *Über die Erfüllbarkeit gewisser Zählausdrücke*, printed pp. 638–649,
PDF 644–655. File: `source/entries/ackermann-1928.ptx`.

## What was done

- Pass 1: read every page image with the OCR text beside it, and wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against 300-dpi zooms, paragraph by
  paragraph. Read every formula from zooms, at 600–1200 dpi where a sign or subscript was in
  doubt. There are no running heads, page numbers or signature marks in the file
  ("Mathematische Annalen. 100. 41" on PDF 647 and "41*" on PDF 649 are left out).
- Figures: cropped the three tree schemata (PDF 651 twice, PDF 654) as
  `assets/ackermann-1928-figure-1/2/3`, each with an empty caption (none is printed) and a
  description. They are not redrawn.
- Pass 3: `./scan validate` reports the source clean, and every reference has its target.
- Displays per page (scan vs. file): 645: 4/4, 646: 2/2, 647: 6/6, 648: 6/6, 649: 4/4,
  650: 3/3, 651: 3/3 (plus 2 figures), 652: 2/2, 653: 4/4, 654: 3/3 (plus 1 figure), 655: 6/6.
- No macros were added to `main.ptx`.

## Structure and numbering

- Introduction (no heading) and §§ 1–4 as `section`s, numbered 1–4 by PreTeXt as printed. No
  division is renumbered.
- Displays (1)–(4) are `number="yes"` (`ackermann-1928-eq-1` … `-eq-4`). (3′) and (4′) have
  `\tag{3'}`, `\tag{4'}` (`-eq-3p`, `-eq-4p`), and references to them are `xref text="custom"`.
- Theorem-like blocks, each with an `<!-- Original: ... -->` comment:
  - PDF 646: the unheaded italic statement "Ist ein derartiger Zählausdruck …" → `theorem`.
  - PDF 647: "Hilfssatz" → `lemma`, with the following "Beweis." (PDF 648) as its `proof`.
  - PDF 649: "Satz" → `theorem`.
  - PDF 652: the Satz run into the sentence "Es gilt dann der folgende Satz:" → the words stay
    in the paragraph, and the italic statement becomes a `theorem`.
  - PDF 650, 653, 655: the italic results of §§ 2, 3, 4 → `theorem` (unheaded on the page).
  - The inductive proofs of the two Sätze carry no "Beweis" heading, so they are plain
    paragraphs.
- PDF 648: "Daraus ergibt sich, daß *der Zählausdruck* … *erfüllbar ist.*" The italic statement
  is part of a sentence, so its words are `<em>` around the display; it is not a block.
- Footnote 2 is marked at the end of display (1) (PDF 645). A display cannot hold a footnote,
  so the `fn` follows the display, with a comment.
- PDF 651: the second schema stands in the middle of the sentence "und sie mit [schema]
  bezeichnen". The paragraph is split around the figure, with a comment.

## Misprints kept as printed (each confirmed on a zoom)

1. PDF 650, second line of the definition of Φ′ᵢ: "Φ′ᵢ(k+1, k) ∼ Φ′ᵢ(k+1, k)". The right-hand
   side also has a prime; the sense calls for Φᵢ.
2. PDF 650, "Φ′ᵢ(3m − 1, c) ∼ Φᵢ(3m − 1, m)": the last argument is "m", not "3m".
3. PDF 651, display "(x)(𝔄′(x, α₁(x), …, α_l(x))": an extra opening bracket that is never closed.
4. PDF 651, "Φ′ᵢ[(a₁…a_m), (b₁…b_k)] ∼ Φᵢ(α_{a_m}…α_{a₁}(x₀), α_{b_k}…α_{b₁}(x₀).": the
   bracket after Φᵢ is not closed.
5. PDF 652, "𝔄″[(a₁, …, a_m), (a₁, …, a_m 1), …, (a₁, …, a_m l)]": no comma before 1 and before l.
6. PDF 654 (twice) and PDF 655 (twice): "z_k" where the list of z ends in z_l elsewhere: "z₁, z₂,
   …, z_k" in the prose at the top of PDF 654, the last line of the long conjunction on PDF 654,
   and the two last displays on PDF 655. At 700–800 dpi the subscript has the arm of a k,
   unlike the thin l of "(Ez_l)" beside it. **Reviewer: please confirm k on the scan.**
7. PDF 655, the first fraction: the exponent of 2 reads "n(1+2k (k+1)² l²", with no closing
   bracket after 2k visible at 1200 dpi. The same expression in the final statement has
   "n(1+2k)(k+1)² l²". Kept without the bracket. **Reviewer: please check; it is near the limit
   of the scan's resolution.**
8. PDF 655: "Φ_n(x, y). ferner 2kn Prädikate": a full point before the lower-case "ferner".
9. Figure 2 (PDF 651): the first node is printed "1)" with no opening bracket. It is part of the
   crop, and the description mentions it.
10. PDF 654 / 655: Γ^p_{ij} (PDF 654, 655) but Γ^p_{ik} on PDF 655 ("die bestimmten Aussagen
    Γ^p_{ik}"). Both kept as printed.

## Faint or worn marks kept at their sensible reading (comments in the file)

- PDF 644: "oder nicht." The full point sits low and to the right; read as a full point.
- PDF 644, footnote 1: the volume number is printed with a broken first 9; read as "99".
- PDF 648, "(a + i, a + i + 1)": the first a is worn and could be taken for u at 1200 dpi;
  read as a.
- PDF 648, "wo 0 ≦ i ≦ n − 2, stimmt": the mark after n − 2 is a comma, perhaps with a speck
  above it. Likewise the end of the first line of "Φ₂(a+n−1, a) ∼ …": read as commas.
- PDF 648: "eın" (i without its dot) and "ganzε" (worn e) are read as "ein" and "ganze".
  PDF 649: "darauf", whose d is half broken. PDF 650: "daß", whose a is worn.
- PDF 651, display "(x)(𝔄′(x, α₁(x), …": the marks after x and after α₁(x) look like points;
  read as commas.
- PDF 653, heading of § 4: "y. z₁" has a low point; read as a comma.
- PDF 654: "r. B." The first letter looks like an italic r, a wrong-fount or damaged z; read as
  "z. B.", with a comment.
- PDF 652, the exponent "3m−2" of the fraction in the Satz: the last digit is blurred at
  1000 dpi. Its shape fits 2 (round top, flat foot), and it agrees with the 3m+1 = 3(m+1)−2 of
  the proof.
- PDF 653, final statement of § 3: the exponent of 2 is set as n·l², like "2^{n·l²}" two lines
  above. The dot between n and l is barely visible at 1100 dpi.

## Judgments for the reviewer

- **Quantifier**: "(Ex)" with an italic capital E, as Hilbert–Ackermann print it. The E looks
  heavy, but it is the same weight as the letters around it. Written as `(Ex)`.
- **Conjunction "&"** on PDF 654 (long display): written `\&`. The display is aligned at the
  left, with rows 2–4 indented by `\qquad` as on the page.
- **X_{pi} on PDF 655**: it is paired with Ψ_{pi} and could be a Greek capital chi. Latin X and
  Greek Χ have the same shape, so it is written `X`.
- **Old inequality sign** on PDF 650 ("3m − 1 =|= c + 1"): set as `\neq`, with a comment
  (scans.md).
- **Rows of dots** in displays (PDF 649, 655): written as one `\cdots\cdots…` row inside
  the display.
- The page comments use the printed page numbers 638–649 with PDF 644–655 (offset +6, as in the
  page map). The figure on PDF 654 stands before any text of that page.
- The byline "Von Wilhelm Ackermann in Göttingen." is the `<author>`, with the byline kept in a
  comment.

## References outside the book

- Footnote 1, 4: Bernays and Schönfinkel, Math. Annalen 99, not in this book (XREF comments).
- Footnotes 2, 3, 5: Hilbert–Ackermann, *Grundzüge der theoretischen Logik* (XREF comments).
- "im § 3" (PDF 655) is an `xref` to `ackermann-1928-sec-3`.

## Renumbered divisions

None.

## Conventions to add

- **Existential quantifier**: "(Ex)" with an italic E, written `(Ex)` (ordinary math E).
- **"∼" (same truth value)**: written `\sim`.
- **Logical "&"** in formulas: written `\&`.
- **Old "=|=" sign** (equals crossed by a vertical stroke): written `\neq`, with a comment.
- **Capital X beside Ψ** (possibly Greek chi): written `X`.
- **A row of dots in a display** (an elided middle row of a list): written as an `mrow` of
  `\cdots\cdots…`.

## Unreadable

Nothing.
