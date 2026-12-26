# Notes: behr-1928, "Mendelismus" (J. v. Behr), PDF 728–757

## What was done

- Pass 1: read every page image with the OCR beside it. Wrote `manifest.md`.
- Pass 2: wrote the whole entry in `source/entries/behr-1928.ptx`, from the heading on PDF 728 to
  "(Eingegangen am 20. 10. 1927.)" on PDF 757. The prose comes from the OCR, checked against zooms.
  Every formula was read from 300–1000 dpi zooms; the OCR of the mathematics is useless.
  There is a page comment at every printed page, 722–751.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`, and there are no figures and no crops.

## Structure and numbering (for the reviewer)

- §§ 1–6 are `section`s with ids `behr-1928-sec-1` … `-sec-6`. PreTeXt's numbering 1–6 matches the
  page, so no division was renumbered.
- The article's single label series (1)–(103) labels both displays and paragraphs. All of it is
  hand-labelled:
  - Displays: `\tag{N}` or `\tag{!N}`, with id `behr-1928-eq-N`.
  - Paragraphs: the label is printed at the start of the paragraph's text, with id
    `behr-1928-par-N`.
  - Every in-text reference "(N)" is an `xref text="custom"` to the display or paragraph it names.
  - The text cites the "!" equations without the "!" ("nach (21)" for (!21)). These references are
    linked to the "!" displays.
- Two displays on PDF 735 carry a bare "!" with no number. They are tagged `\tag{!}`, as printed.
- Two references are printed without brackets: "[s. 59]" (PDF 749) and "(nach 77)" (PDF 751).
  They are kept as printed, linked to (59) and (!77).
- Some references are inside displays: "[nach (20a)]" in (23), "[nach (21)]" (PDF 735),
  "[nach (37)]" in (!54a), "[nach (55a)]" (PDF 745 and in (!77b)), "[siehe (77a)]" in (99),
  "und nach (100):" in (102). They are plain `\text` inside the mathematics and are not linked.

## Judgments a reviewer should check

1. **Star symbol (PDF 735 onward).** The bold six-pointed star written ∗_k, as in ∗_k = ε_k + δ_k,
   is transcribed `{\ast}_k`. The author calls them "Sterne" (PDF 740, 741). The glyph is a bold
   star, larger than a text asterisk.
2. **Symbolic relations "< =", "= >", "< ≠" (PDF 746 onward).** They are printed as two separate
   signs with a space between, and are written `\lt =`, `= \gt`, `\lt \neq`. They are not ≤ or ≥:
   the author defines them as relations between index patterns (PDF 746).
3. **Old not-equal sign.** It is printed as two bars crossed by a vertical stroke and is written
   `\neq` (from PDF 744 on).
4. **Index stroke `a_{|}`, `u_{|r}`, `o_{|}` (PDF 744, 746–750).** A short vertical stroke stands
   in the subscript position. On PDF 744, (58b) "o_| = o_|[n]", I first read it as a broken i, then
   set it as the stroke because the author introduces the notation on PDF 746.
5. **Gene numerals (PDF 731).** I, II, III, IV are set as `I`, `\mathit{II}`, … in math italic,
   as the page shows them.
6. **v versus ν (PDF 739–744).** In (38), (!39), (!43) and on PDF 744–745, v_i is Latin italic v
   (rounded bottom), the same letter as the v_i in "v_i = σ_i oder ∗_i". The summation indices
   μ, ν in §§ 2–3 are Greek ν (pointed).
7. **α versus a (PDF 756–757).** In "Ist α die Anzahl …" and in the exponents 2^{α−1}, 2^{α−n},
   the letter is Greek α (open, with horns). Compared at 900 dpi with the italic a_1 directly below.
8. **Latin w beside ω.** In some places the page prints a Latin w where ω is meant: w_i(∗) on
   PDF 751, w^{(1)} on PDF 752, w_i(a_i) on PDF 755 (twice), w_1(∗) in (99), w^{(1)} in (101). All are
   kept as printed, with comments. Elsewhere the letter is ω.
9. **Table (10), PDF 732.** It is set as a bordered `array` inside the numbered display. Each cell
   holds the three values W^α, W^β, W^γ, as printed.
10. **Strip picture, PDF 737.** The printed picture of five empty boxes is an inline bordered
    `array`.
11. **Scheme on PDF 749.** The table of difference quotients is set as an unlabelled display
    `array`, with "usw." in its last row.
12. **(66) and the long displays.** Brace-grouped multi-line displays (12), (66), (68) and S^{(4)}
    use `\left\{ \begin{aligned} … \end{aligned} \right.` for the large left brace of the page.

## Kept as printed (true misprints, confirmed on zooms)

- PDF 737: "ε_{ν−1} ε_n". The subscript letter is a pointed ν, not n (zoomed at 900 dpi).
- PDF 736, (28): the second and third lines begin "= σ'_1σ'_2 =", repeating the left side.
- PDF 749: "f^m{1,2,3 / 1,2,3}" is printed without the parentheses of f^{(m)}.
- PDF 747, (68): "S^{(m−s)}(η_1, η_2, …,)" has a comma before the closing parenthesis.
- PDF 750, (!77a): "da a_1 nur gleich." ends there; the value (1) is not printed.
- PDF 752: in the overlined display, σ_1 on the left has no prime, while σ'_4 σ'_5 σ'_6 do.
- PDF 756, (99): "i = 2. …, n" has a point after the 2.
- PDF 745: the label "65)" is printed without its opening parenthesis. It is tagged (65).
- PDF 728, footnote 3: no final full stop.

## Faint or broken marks kept at their sensible reading (comments in the file)

- PDF 731: the first "I" of (I, I) is damaged.
- PDF 736: the comma after "Problemstellung" looks like a point, and there is a speck after "zu".
- PDF 737: the "u" of "Häufigkeiten" is broken.
- PDF 738: "wobei die" has a broken i, and "es" in "ist es klar" has a broken e.
- PDF 739: the closing parenthesis of "(36)" is broken.
- PDF 742: in (50) the numerator 1 looks like a capital I, and the last subscript a_n shows only
  "a". In (53) the closing parenthesis of (n) is broken.
- PDF 743: "1, 2, .., n" in (55).
- PDF 744: in the second line of (60), o_i looks like υ.
- PDF 746: in (66), o_2 looks like u_2 (twice). In the example product, "1, 2, 1. 2" has a point
  for the last comma.
- PDF 748: some commas inside braces print as points ("1, 1. 2", "1, 1. 1").
- PDF 748: "u_{|1} < ≠ o_|" has an o that looks like the figure 0.
- PDF 749: "letzten" has a broken l.
- PDF 749, (74a): ". , ." in the lower row of a brace.
- PDF 750: the r of "wir" is broken.
- PDF 753, (81): the o of o_i looks like 0.
- PDF 754: "1, 2, …. n".
- PDF 757, (103): "a_2, …. a_n".
- PDF 734: a stray point in "man .die".

## Conventions to add

- Bold six-pointed star symbol (behr-1928): `{\ast}`.
- Old not-equal sign (two bars and a vertical stroke): `\neq`.
- Symbolic relations printed as two separate signs ("< =", "= >"): `\lt =`, `= \gt`.
- Index-slot stroke in a subscript: `_{|}`.
- A two-row brace argument f{upper / lower}: `\begin{Bmatrix} … \\ … \end{Bmatrix}`.
- Paragraphs carrying an equation-series label: `p` with an id `<entry>-par-N`, the label in the
  text, and an "Original" comment.

## Renumbered divisions

None.

## References to other entries

None. The article cites only the three works in its footnotes, all outside the book.

## Display count

Every display on each page was transcribed as an `md`. Each multi-line display became one `md`
with an `mrow` per printed line, except where the page sets a brace around several lines, as in
(12), (66), (68), S^{(4)} and the display before (72). Those are one `mrow` with `aligned`.
