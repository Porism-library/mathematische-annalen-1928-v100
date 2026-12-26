# Notes: courant-1928

Courant, Friedrichs, Lewy, *Über die partiellen Differenzengleichungen der mathematischen
Physik*, printed pp. 32–74, PDF 38–80. File: `source/entries/courant-1928.ptx`. Figures:
`assets/courant-1928-figure-1…11.{pdf,svg}`. Manifest: `manifest.md`.

## What was done

- Pass 1: read the OCR text of PDF 38–80 and laid out the structure (manifest).
- Pass 2: transcribed the whole article, from the title to "(Eingegangen am 1. 9. 1927.)".
  The article starts at the top of PDF 38 and ends on PDF 80; no page is shared with
  gruss-1928 or menger-1928. Prose is from the OCR, read against 300-dpi zooms of every
  paragraph with mathematics; all mathematics was read from zooms (300 dpi, and 500–1200 dpi
  for subscripts, primes, bars and doubtful signs). A page comment marks each of the 43 pages.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan. Two places differ in form only: on
  PDF 69 the displays (7) and (8) are one `md` with two numbered rows; displays inside
  footnotes (fn. 3, 7, 11, 18, 19, 25) are set inline, each with a comment.
- Counts: 43 page comments, 28 footnotes, 11 figures, 2 sections, 12 subsections, 11
  subsubsections, 1 `paragraphs` (the Anhang heading).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. Der elliptische Fall | Section 1 | courant-1928-I |
| II. Der hyperbolische Fall | Section 2 | courant-1928-II |

Subsections (§ 1–§ 4 of Part I, § 1–§ 8 of Part II) and the numbered parts 1.–5. inside them
keep their printed numbers. No reference in the book to Parts I/II by number except inside
this entry ("Teil II, § 6", "1. Teil § 4", "im ersten Teil, § 4"), all linked.

## Judgments a reviewer should check

- **The Anhang (PDF 73).** "Anhang. / Ergänzungen und Verallgemeinerungen." is a centred
  heading over §§ 5–8, whose numbers continue Part II (fn. 11 cites "Teil II, § 6"). To keep
  the printed numbers 5–8, §§ 5–8 stay subsections of Part II, and the heading is a titled
  `paragraphs` (with an empty `p`) at the end of § 4. The alternative (a third section
  "Anhang" holding §§ 5–8) would renumber them 1–4.
- **Equation numbers.** Part II restarts at (1), so all labels are hand-written (`\tag`).
  Part II § 4 continues (11)–(14), and the Anhang (15)–(30).
- **Displays in footnotes.** (10) (fn. 18, PDF 57) and (15) (fn. 19, PDF 60) are labelled
  displays inside footnotes; they are inline in the footnote with the label as text, and
  every reference to them points at the footnote (`courant-1928-fn-18`, `-fn-19`). Both are
  displayed again later (PDF 62, 63) under the same label, with ids `-I-eq-15-bis`,
  `-I-eq-10-bis`; "(vgl. (15), S. 54)" and "(vgl. S. 51)" there point at the footnotes.
- **Footnote marks inside displays.** fn. 3 (in (4), PDF 42) and fn. 10 (PDF 49): placed right
  after the display, with a comment.
- **Footnote on a heading.** fn. 8 stands on "§ 3." (PDF 48); hung on "Unser Thema".
- **Page references** are linked to the paragraph/division/footnote on that page:
  S. 34 → I § 1.1; S. 35 (1) → eq. (1); S. 36 → paragraph `-p36-definit`; S. 38 → I § 2.1;
  S. 39 → `-p39-minimum`; S. 47 → `-p47-assumptions`; S. 48 → `-p48-boundary`;
  S. 49 → `-p49-facts`; S. 51 → fn. 18; S. 51 ff. → I § 4.2; S. 53 → I § 4.3;
  S. 54 → fn. 19; S. 55 → I § 4.4; S. 59 → Fig. 5/6; S. 61 → II § 2; S. 62 → Fig. 9;
  S. 63 → II § 3; S. 64 unten → fn. 25; S. 67 → II § 6.
- **"(vgl. 5)"** (PDF 43, about G_h'): printed so, left as plain text (probably formula (5)).
- **"(23)"** in § 6 (PDF 75): no formula (23) precedes; left unlinked with a comment
  (probably (22) is meant).
- **a or α** (PDF 71, 72, 79, 80): the subscripts of u_{α'}, u_α, P_{α'}, P_α are too small to
  settle by shape; written α after the labels α', α of Fig. 10, which are clearly Greek.
  Reviewer please check.
- **Subscript in (27)** (PDF 77): denominator of C_4/C_? read as C_3 (closer in shape to the
  C_3 of the line above than to C_5); 5 not excluded.
- **Fig. 2 middle label** (PDF 57): a label on the dividing line, probably R₂; described so.
- **Fig. 3** is not cited in the text.
- **α on PDF 50** ("E_n(P;Q) > α > 0", "α/4^m"): read as Greek by its open shape.
- **Ḡ on PDF 52** ("zu einem in G als Teilgebiet enthaltenen Teilgebiete Ḡ"): the bar is
  clear at 600 dpi and kept.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 42: B(u,u) = (u_{xx} + u_{y ȳ})² — no bar over the second x.
- PDF 48, fn. 7: "y = Σ c^{(ν)} u^{(ν)}" for the expansion of g; and c^{(ν)} = ΣΣ g u^{(ν)} without h².
- PDF 60: (14) has Σ v(P̄_h) without the square that the display before has.
- PDF 62: the integral ∬(∂²f/∂x² + 2∂²f/∂x∂y + ∂²f/∂y²) has no squares.
- PDF 67: "u_{tt} − u_{x x̄}" (no bar on the second t; PDF 65 has u_{t t̄}).
- PDF 69: "Indentitäten"; "des allgemeinen Problem".
- PDF 70, fn. 25: left side "|u_{S_1} − u_S |" (S₂ expected); last fraction u‵/δ where the
  first has u'/h.
- PDF 71: ∂²u/∂t² − ∂²u/∂t² = 0 (second should be ∂x²); (13) has "− u_3", "− u_4".
- PDF 72: "nach x_1, y_2, t differenzierbaren Funktion".
- PDF 74: (17) re-displayed with binom(2n, n − i) where § 5 has n + i.
- PDF 57: "w_h die Verfeinerung der Maschenweite beschränkt" (a word such as "bei" seems missing).
- PDF 55: "in einem Gitterpunkt G_h"; fn. 5 "H. Henky"; fn. 24 "(98 1928)".

## Faint marks read at their sensible reading (no question raised)

- PDF 38: "Gl·ichungen" (broken e) → Gleichungen.
- PDF 41: "adjungier‘" (faint t) → adjungiert.
- PDF 43, fn. 4: "Ordnvng" (worn u) → Ordnung.
- PDF 50: "E_ν{P;Q)" (broken parenthesis) → (P; Q).
- PDF 74: "= 0:" after (18) → full stop.

## Conventions to add

- Old not-equal sign (= crossed by a vertical stroke, PDF 48, 51) → `\neq`.
- Reversed prime (‵) used as a second difference symbol beside ′ (PDF 66–77) → `u^{\backprime}`.
- κ (mesh ratio, PDF 60, 67–80) → `\kappa`; ϱ (PDF 60) → `\varrho`.
- Fraktur ℜ, 𝔖 as names of boundary expressions (not real part) → `\mathfrak{R}`, `\mathfrak{S}`.
- "tg" for tangent → `\mathrm{tg}`.
- Double/triple sums printed as ΣΣ with one limit under the pair → `\mathop{\sum\sum}_{G_h}`.
- Backward differences with a barred subscript → `u_{\bar{x}}`, `u_{x\bar{x}}`.
