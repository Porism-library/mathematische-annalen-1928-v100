# Manifest: behr-1928, "Mendelismus" (J. v. Behr)

Printed pages 722–751, PDF pages 728–757. The entry starts at the top of PDF 728, where the
heading opens the page, and ends on PDF 757 with "(Eingegangen am 20. 10. 1927.)". The rest of
PDF 757 is blank. The next entry (van-der-waerden-1928) begins on PDF 758.

## 1. Front matter

- Title: "Mendelismus." (the full stop is dropped in `<title>`).
- Byline: "Von J. v. Behr in Köln." becomes `<author>J. v. Behr</author>`, with the place recorded in a comment.
- No abstract, date, keywords or acknowledgements. The closing line "(Eingegangen am 20. 10. 1927.)"
  is kept as the article's last paragraph.

## 2. Divisions

| printed | title | xml:id | starts |
|---|---|---|---|
| § 1. | Einleitung | behr-1928-sec-1 | PDF 728 |
| § 2. | Ein Erbfaktorenpaar | behr-1928-sec-2 | PDF 729 |
| § 3. | Mehrere Erbfaktorenpaare | behr-1928-sec-3 | PDF 732 |
| § 4. | Der mathematische Kern des Problems | behr-1928-sec-4 | PDF 735 |
| § 5. | Gekoppelte Genreihen | behr-1928-sec-5 | PDF 743 |
| § 6. | Die Transformation der statistischen Korrelationsmaße | behr-1928-sec-6 | PDF 752 |

The sections follow in their printed order, so PreTeXt numbers them 1–6, the same as the page.

## 3. Numbered items

The article has one running series of labels, (1) to (103), with letter suffixes (5a, 8a, 17a, …).
Some labels carry a "!" prefix, which marks a symbolic equation: (!19), (!21), (!22), (!24), (!25),
(!25a), (!26), (!27), (!39), (!43), (!54), (!54a), (!69a), (!77), (!77a), (!77b). Two displays
carry a bare "!" with no number (PDF 735).

The same series labels displays and also paragraphs. A paragraph label is printed at the start of
a paragraph: (3), (4), (7), (8a), (20), (20a), (27a), (30), (31), (31a), (33), (35), (36), (42a),
(46), (48), (50b), (55b), (58b), (76).

- Labelled displays are `md/mrow` with `\tag{…}` and an id `behr-1928-eq-N`, where N is the label
  without the "!" (eq-19 has `\tag{!19}`).
- Labelled paragraphs are `p` with an id `behr-1928-par-N` and the label as printed at the start
  of the text, after a comment `<!-- Original: paragraph labelled (N) -->`.
- The series cannot be left to PreTeXt to number, because it mixes paragraphs, letter suffixes and
  "!" labels. Everything is labelled by hand and nothing has `number="yes"`.
- Several labels exist only in their "!" form, for example (!19), which is cited in the text as
  "(19)". The text's references are linked to them. Every printed label was transcribed where it
  stands.

## 4. Numbering

The book is a journal volume (`porism.numbering="article"`). Sections show as 1–6. Equations are
hand-tagged.

## 5. Notation and macros

No new macros. Readings used:

- `{\ast}_i`: the bold six-pointed star of the original. The author calls these symbols "Sterne"
  (PDF 740), so it is not κ. It is braced so that subscripts attach cleanly.
- `\bar{\nu}`, `\bar{\varepsilon}_k`, …: the "Querbalken" (overbar) that marks a symbolic factor.
- `\equiv`: the symbolic equality sign of (8) and (9) and in some identities.
- `\neq`: the old not-equal sign (two bars crossed by a vertical stroke).
- `\lt =`, `= \gt`, `\lt \neq`: the author's "symbolische Ungleichungen". They are printed as two
  separate signs, "< =", "= >", "< ≠", and are kept as two signs.
- `a_{|}`, `u_{|r}`, `o_{|}`: the index slot, a short vertical stroke written in place of the index
  ("ohne Index", PDF 746).
- `\begin{Bmatrix} … \\ … \end{Bmatrix}`: the two-row braces of f^{(1)}{…}, h^{(1)}{…}, d^{(1)}{…}.
- `\sum\nolimits^{(c)}`: the partial sums Σ^{(c)}.
- `\leqq`, `\geqq`: as the book's conventions require.
- Roman gene numerals I, II, III, IV are written `I`, `\mathit{II}`, ….

## 6. Bibliography

There are three footnotes on PDF 728 and no reference list: Weinberg (Archiv für Rassen- und
Gesellschaftsbiologie 7, 1910), Tietze (ZAMM, Oktober 1923), and v. Behr (Diss. Göttingen 1924).
They are kept as footnotes, with `pubtitle` and `articletitle` as the conventions require.

## 7. Figures and tables

- There are no figures.
- (10), PDF 732, is a 3×3 table of Mendel numbers. It is set as a display `array` with borders,
  because it is numbered as an equation.
- (45), PDF 741, is a 6-column scheme of stars and σ. It is set as a display `array`.
- The small picture of a five-box strip on PDF 737 is set inline as a one-row bordered `array`.
- The difference-quotient scheme on PDF 749 is set as an unlabelled display `array`.

## 8. Render risks

- Many `Bmatrix` constructs, and long displays of several lines (PDF 746–748). Some lines are wide,
  for example in (66) and the n = 3 equations.
- Two displays carry a `\tag{!}` with no number.

## 9. Unreadable

None.

## 10. Looks wrong in the original (kept as printed)

See notes.md, "Kept as printed".

## 11. Judgments

See notes.md.
