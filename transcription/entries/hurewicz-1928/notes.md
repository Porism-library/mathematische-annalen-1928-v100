# Notes: hurewicz-1928, "Dimension und Zusammenhangsstufe" (W. Hurewicz, K. Menger)

Printed pages 618–633, PDF 624–639. The entry runs from the title on PDF 624 to
"(Eingegangen am 15. 10. 1927.)" on PDF 639, the Anhang (by Hurewicz alone) included.

## What was done

- Pass 1: every page read whole, then in zooms (300 dpi for paragraphs, 600–900 dpi for
  relation signs, subscripts and footnote marks). Manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the image sentence by sentence,
  italics read from the image; all mathematics read from the image.
- Pass 3: `./scan validate` clean, and every reference has its target.

Counts: 5 sections (1–4 and the Anhang), 7 theorem blocks, 19 displays (PDF 633: 1, 634: 1,
635: 1, 637: 4, 638: 4, 639: 5; the other pages have none, which matches the page),
36 footnotes (1–31 with 16a, 23a, 24a, 26a, 29a), no figures, no new macros.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| "Anhang." (unnumbered) with the title "Ein Additionssatz" | section 5 | hurewicz-1928-anhang |

Sections 1–4 keep their printed numbers (hurewicz-1928-sec-1 … sec-4).

## Conventions to add

- Rounded inclusion signs (curved < and >, PDF 631, 632, 633 …) are `\subset`, `\supset`;
  the straight `<`, `>` of the same pages are the order signs. Compare PDF 631: "r' > r"
  (straight) against "U_i ⊃ A_i" (curved).
- ⊂ with one bar beneath (Menger's sign, defined in fn 26a, PDF 634: "W ⊆ U für W̄ ⊂ U"):
  `\subseteq`.
- Capital Π as an intersection over an index range (PDF 631, A = Π_{k=1}^∞ A_k): `\prod`;
  Π_r, Π'_r as names of sets (PDF 635–639): `\Pi_r`.
- Set intersection is printed as a centred dot: `\cdot`.

## Judgments for the reviewer

1. **Theorem blocks without heading** (PDF 630): the italic paragraphs "Es sind demnach die
   beiden folgenden Sätze äquivalent: / Jeder … Teil, und / Jeder … Mannigfaltigkeit." are
   one `theorem` (intro sentence included, since it is italic too); "Unter den kompakten
   Räumen … identisch." is another. Italic statements run into a paragraph (PDF 625–632,
   e.g. "Jeder Raum, welcher …", "Ist der n-dimensionale kompakte Raum R keine Cantorsche
   Mannigfaltigkeit, …") stay `<em>` in the paragraph. The recalled theorem "Ist R ein
   höchstens n-dimensionaler kompakter metrischer Raum, …" (PDF 631) is roman and continues
   the paragraph begun on PDF 630, so it stays prose.
2. **Satz 1, Satz 1', Satz 2, Additionssatz** are `theorem`s titled with the printed name.
   They share the block counter with the two unheaded theorems, so the build shows e.g.
   "Satz 4 (Satz 1)". A reviewer may prefer another arrangement; the printed name is kept.
3. **Anhang heading**: a section cannot take a subtitle, so the two heading lines are joined as
   the title "Anhang. Ein Additionssatz"; the byline "Von Witold Hurewicz." is
   `<author>Witold Hurewicz</author>` on the section (PDF 633).
4. **Footnotes on headings moved**: fn 24 (on "Ein Additionssatz") hangs on "Ehe wir"; fn
   24a (on "Satz 1") is placed at the start of the statement of Satz 1 (PDF 633).
5. **Labelled conditions** ((1)–(3), (1')–(3'), 1.–3., a')–c'), 1'.–3.) are set as
   paragraphs beginning with the printed label, not as `ol`, since PreTeXt list markers
   cannot carry primes. Their formulas are inline.
6. **Footnote 30 printed twice** (PDF 637, after "M·C." and after "dimensional"): this is
   a deliberate second reference to the same note, not a stray mark, so the note sits at
   the first mark and the second is an `xref` with text "30)".
7. **Footnote 31** has two paragraphs; joined into one (comment in the source).
8. "Zusatz bei der Korrektur" (fn 31) and the headings "Satz 1" etc. are letterspaced;
   "Zusatz …" is `<em>`. In Satz 2 the letterspaced roman words "Voraussetzungen." and
   "Behauptung." are plain text inside the (italic) statement.

## Uncertain readings (a person should look)

- **fn 17, PDF 630**: "Loc. cit ⁶)." The small superscript digit is faint; read as 6 (link
  to fn 6) but 5 or 9 cannot be excluded at 1200 dpi. Changes which note is cited.
- **PDF 632, line 1**: "A_n ⊂ Σ U_i": the subscript reads n (no ascender), where the
  argument needs A_k. Kept as n, with a comment.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 627: "… zusammenhangslos sei Es sei dann …": no full stop after "sei".
- PDF 627: "abgeschlosse Mengen".
- PDF 629: "welcher keine n-dimensionale Mannigfaltigkeit ist" (no "Cantorsche").
- PDF 630: "zusammenhänden" for "zusammenhängenden".
- PDF 631: "enthalteu"; PDF 635 (fn 27): "anzuweuden" (turned n).
- PDF 632, fn 23: "B_i = A_i = (R − Σ U_k)": second sign printed "=", presumably "·".
- PDF 632, fn 23: "A_k ⊂ U_k" (presumably A_k ⊂ Σ U_k).
- PDF 633: "W'_k = W_k − W_k·Σ_{i=1}^{k−1} W̄_i (k = 1, 2, …)" though W'_1 is defined
  on the line before.
- PDF 634: "die in V_i, aber in keiner der Mengen V_1, …, V_{i−1}" (U_i expected); last row
  of the array "V_1^{n+1}, V_2, …, V_m^{n+1}" (V_2 without superscript); "W_1, W_2, …. W_m"
  without a comma before W_m.
- PDF 635: Satz 2, condition 3: "irgend r Mengen A_r" (A_k expected).
- PDF 635, fn 28: "Proc. Ac. Amst. 29 (1920)".
- PDF 636: "r ≧ dim s + 2" with lower-case s; fn 29a: "meine sub ¹) zitierte Abhandlung"
  (Hurewicz's own paper is in fn 11 and 26; fn 1 is Menger's). The link goes to fn 1, as printed.
- PDF 637: "2'. R' = Σ_{i=0}^m A'_i" (lower limit 0); "abgesshlossenen".
- PDF 638: case a): "der Durchschnitt Π'_r M" with a prime.
- PDF 639: "3'. Ist Π'_r Durchschnitt von irgend r Mengen A'_i" (F'_i expected);
  "U'_1, …, U'_m", "F'_1, …, F'_m" with subscript m, not m'.
- The Additionssatz is stated with "≦ r" on PDF 632 and with "< r" in the Anhang (PDF 638);
  both read on zooms and kept.

## Faint or broken marks kept at their sensible reading (no question raised)

- PDF 624 fn 1: a speck over the "e" of "Note" (dirt).
- PDF 626: "enthielte" with a broken n; PDF 631 fn 21 "größer" with a broken e; PDF 634
  fn 25 "Beweises" with a broken B; PDF 637 "nun" with a broken n.
- PDF 630: the stop after "… zusammenhängend ist" before "Anderseits" is faint (could be a
  comma); read as a full stop.
- PDF 625 fn 4: "S. 305" (the other Proc. Amsterdam 30 references are S. 705–707); the
  digit reads 3 on the zoom and is kept.

## Spellings kept

"Insbesondre" (PDF 626) beside "Insbesondere" (PDF 627); "nicht-leeren" (printed with a
hyphen mid-line) beside "nichtleere" (PDF 629); "Anderseits"; "implizite"; "Durchschnittssatze".
