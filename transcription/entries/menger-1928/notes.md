# Notes: menger-1928

Karl Menger, *Untersuchungen über allgemeine Metrik*, Math. Ann. 100, pp. 75–163 (PDF 81–169).
File: `source/entries/menger-1928.ptx`. The entry begins at the head of PDF 81 and ends with
"(Eingegangen am 10. 5. 1927.)" on PDF 169; nagy-1928 starts on the next page.

## What was done

- Pass 1: manifest (`manifest.md`) from the OCR text and the page images of PDF 81–169.
- Pass 2: the whole entry was transcribed page by page. Prose comes from the OCR, checked against
  the page image. Mathematics comes from the page images, with 300–600 dpi zooms wherever it was
  dense (about 200 zooms in `zoom/`). Every printed page has its `<!-- page N (PDF M) -->` comment
  (75–163, all present and in order).
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros added to `main.ptx`. No bibliography; all citations are footnotes.

## Structure

- Title and byline (PDF 81): `<author>Karl Menger</author>`; the byline "Von Karl Menger in Wien."
  is kept in a comment.
- Inhaltsübersicht: a `tabular` in an `assemblage` in the chapter `introduction` (a `paragraphs`
  is not allowed there), with the page numbers as links to the parts.
- Einleitung: a `section` (unnumbered in the original; see Renumbered divisions).
- Erste / Zweite / Dritte Untersuchung: `section`s with the printed heading as the title, e.g.
  "Erste Untersuchung: Theorie der Konvexität". Each prints its own list of sections under the
  heading; that list is kept in the section's introduction, as links with the printed wording.
  (The list's wording differs slightly from the headings: "Mittelpunkte in kompakten konvexen
  Räumen" against the heading "Die Existenz von Mittelpunkten …", and so on. Both are kept as printed.)
- The numbered sections 1.–12. (first and second Untersuchung) are `subsection`s. In the third,
  I. and II. are `subsection`s and their numbered sections are `subsubsection`s.
- The Vorbemerkung of the second Untersuchung (small type) is an `assemblage` in its introduction.
- Footnotes: menger-1928-fn-1 … fn-13 and fn-7a, with the original's numbers in comments. The
  original numbers continuously through the article (1–13, with "7a" on page 105).

### Renumbered divisions

Because the Einleitung is a section, PreTeXt numbers the divisions:

| printed | PreTeXt | xml:id |
|---|---|---|
| Einleitung (unnumbered) | 1 | menger-1928-einleitung |
| Erste Untersuchung | 2 | menger-1928-u1 |
| Erste, 1.–12. | 2.1–2.12 | menger-1928-u1-sec-1 … -12 |
| Zweite Untersuchung | 3 | menger-1928-u2 |
| Zweite, 1.–12. | 3.1–3.12 | menger-1928-u2-sec-1 … -12 |
| Dritte Untersuchung | 4 | menger-1928-u3 |
| Dritte, I. / II. | 4.1 / 4.2 | menger-1928-u3-I / -II |
| Dritte I, 1.–3.; II, 1.–8. | 4.1.1–4.1.3; 4.2.1–4.2.8 | menger-1928-u3-I-sec-N, menger-1928-u3-II-sec-N |

Every reference inside the entry to these divisions is an `xref` with the printed wording. A
reviewer may prefer the Einleitung back in the chapter introduction (as a titled paragraph, or
untitled) so that the Untersuchungen are 1, 2, 3; I kept it a section because an introduction
cannot hold a titled `paragraphs` together with the contents table.

## Theorem-like blocks

- The italic unnumbered statements ("Wir beweisen: …", run-in italic theorems) are `theorem`s
  with no title. Each has an `Original` comment. Proofs that follow without a printed "Beweis"
  are plain paragraphs.
- Named: "Satz von der Existenz geodätischer Bögen" (`theorem` with that title); "Korollar" (`corollary`).
- Zweite Untersuchung: Satz 1–8 (`theorem`, titles "1"–"8"); Theorem I, II, III (`theorem`, titles
  "I", "II", "III"); Satz (†), (††), (†††) (`theorem`, titles "(†)" etc.; the statements are in
  roman type in the original); Annahme 1–6 (`assumption`, titles "1"–"6").
- Dritte Untersuchung: the conditions S_n, O_n^e, P_n^e, U_n, O_n^s, C_n^s, O_n^m (twice), P_n are
  `axiom`s titled with the label and the name, e.g. "U_n (Simplexungleichung)".
- Definitions: "konvex" (PDF 88) and "Dreitripeleigenschaft" (PDF 113) are `definition`s.
- Short italic statements printed inside a paragraph (the numbered properties 1.–4. of the
  Zwischenbeziehung, the conclusions "Es ist also …") are kept as `<em>` in the paragraph.

## Displays and labels

- Hand labels: (†), (††), (†'), (††'), (*), (**), the three-star label on PDF 127, and
  "(Volumsformel)". Each is written with `\tag{…}` and has its own xml:id (the same label recurs on
  many pages, so the ids carry the printed page: menger-1928-eq-dagger-77 and so on). References
  to them are `xref text="custom"`.
- On PDF 156–157 two displays carry small daggers set lighter than (†)/(††) (they look like ⸸
  with a bar); written `\tag{$\scriptstyle\dagger$}` and `\tag{$\scriptstyle\dagger\dagger$}`.
  A reviewer may want a different glyph.
- Labels written as text in the paragraph (Annahme (†) on PDF 123, Bemerkung (*) on PDF 89) are
  targets on the paragraph.
- The two dot schemata (PDF 86–87) are typeset as arrays of `\bullet` with "Aus"/"folgt" beside
  the braces, not as figures. **I also made the crop `assets/menger-1928-figure-1.pdf/.svg`
  (PDF 86, first schema) while deciding; it is not used and can be deleted.**
- Relation tables (PDF 113, 114, 118, 119) are `array`s in displays, with ditto marks written ”.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 82: "Dreiecksungleichnng".
- PDF 83–84: "falls er sowohl von a als auch von b verschieden ist, einen Zwischenpunkt von a und b
  nennen": c is meant both times.
- PDF 86: "elementargeometsischen" (footnote 4).
- PDF 88: "Untersuchuug".
- PDF 94: "= |p−q|/2^n a_0a_1" at the end of the induction step (2^{n+1} is expected).
- PDF 95: "Dreiecksungleicbung".
- PDF 97: "b_0c + c_1b > b_0b_1" (cb_1 is meant).
- PDF 98: "ap + pq + pb" (qb is meant).
- PDF 100: "nnd" (small type).
- PDF 103: "einen a und b verbindenden Bogen" (a and c are meant); "fast alle \bar{a_n a} < δ" (< ε meant).
- PDF 112: "aq/bq = ap/aq" (the second is presumably ap/bp).
- PDF 118: "gilt a,b,d und b,c,d" in the second half of the proof (a,c,d is meant).
- PDF 120: "bc = ab + bc = 2r" (ab + ac is meant).
- PDF 121: Dreiecksungleichung printed "xy + yz ≧ z".
- PDF 122: "Teilruam" (footnote 7).
- PDF 127: "Gleichnng".
- PDF 133: "antieuklidischen Quintupels" (pseudoeuklidischen elsewhere).
- PDF 135: "Die n+3 Punkte p_2, …, p'_{n+4}" with a prime on the last.
- PDF 137: "(n+3)-Tripel" for Tupel.
- PDF 139: "D(p_1, …, p_{n−2}) = 0" (n+2 is meant).
- PDF 142: in (††), the second and third factors are both printed "(p_1p_2 − p_1p_3 + p_2p_3)"
  (checked at 600 dpi). The third factor of the true identity is (p_1p_2 + p_1p_3 − p_2p_3).
- PDF 146: Theorem III refers to "Theorem I" for conditions that are those of Theorem II.
- PDF 150: "(ac + bc) = 2ϱ" (≤ expected); kept.
- PDF 161: "reduziert sich … auf p_1, p_2, …, p_n" with commas (the volume p_1p_2…p_n is meant).
- PDF 165: "Posivitätsbedingung", "Positivitätsbedinguug".
- PDF 167: "ed = ce = de = √2" ("be" is presumably meant for the first).
- PDF 122 (Satz 1, case A): "(Bemerkung (*))" — no Bemerkung (*) about points with given
  distances is printed before this place in the second Untersuchung. The only earlier
  "Bemerkung (*)" is the one on compact spaces in the first Untersuchung (PDF 89). Kept as printed, without a link.

## Judgments a reviewer should check

1. **Subscripts 2/3 (and 1) in this type are much alike.** Where they could not be told apart even
   at 600 dpi I chose the reading the mathematics requires and said so in a comment:
   - the relation tables on PDF 113, 114, 118 (every row checked against Eigenschaft 3; all agree);
   - **PDF 119, row 4 of the table** ("Aus I_3 und II_1 folgt III_3 und IV_1"): uncertain. Rows 1–3
     and 5 agree with the Forderungen stated below, but row 4 does not obviously. **A reviewer should
     look at this row.**
   - PDF 132: "p'_4p_3^1 = p'_4p_3^2 = p'_1p'_2, p'_4p'_1 = p'_3p'_2, p'_4p'_2 = p'_3p'_1";
   - PDF 156–157: the twelve-term distance r(…) (†) and the six instances of U_2. Read by structure
     (pairs 1-2, 1-3, 2-3 in the three lines of (†)).
   - PDF 164: "p_2p_6 = p_3p_7".
2. PDF 83: the subscripts i_{\bar n} (with bar) and i_n (without) alternate in the displays after
   (†); transcribed as the page shows, comment in the file.
3. PDF 102–104: the convexified distance is printed with an overline over both letters (\overline{ab});
   written `\overline{ab}`; the ordinary distance stays `ab`.
4. The closures \bar{Z}(a,b), \bar{Z}[a;b], \bar{U}(a;r), \bar A are written with `\bar{}`.
5. PDF 155: the superscript of the weak null condition reads "s" (O_n^s, schwach), unlike "e" in
   O_n^e and "m" in O_n^m.
6. The exponent on PDF 151–152 is the curly kappa (ϰ); written `\kappa`.
7. The not-equal sign is printed as "=" with a vertical stroke; written `\neq` throughout.
8. Small type (several remarks, the Vorbemerkung, the n=1 and n=2 discussions) is not marked;
   each such passage has a comment "Small type in the original …".
9. Letter-spaced words (gesperrt) and italic words are `<em>`. Bold words ("euklidische Lösung",
   "pseudoeuklidische Lösung", "euklidisch", "pseudoeuklidisch vom Grade n") and the bold case labels
   a), b), b'), b''), \bar b''), \bar{\bar b}'') on PDF 128–130 are `<alert>`.
10. Page references "S. 79", "S. 76", "S. 87", "S. 106", "S. 107", "S. 111", "S. 119", "S. 131",
    "S. 144f." are `xref text="custom"` to the paragraph, definition, theorem or section on that page.
11. The "Eingegangen" line is the last paragraph of the last subsubsection.

## Faint marks (sensible reading kept, noted in comments)

Broken letters: "metrisierten" (PDF 88, middle of the word missing), "Zwischenbeziehung" (PDF 101),
"konvexifizierbar" (PDF 102), "Bedingungen" (B looks like P, PDF 112), "Durchschnitt" (PDF 109),
"Punktes" (P like F, PDF 134), "linearen" (PDF 122), "einbettbar" (PDF 122); "Darauŝ" (speck, PDF 140);
a speck over p^1_{n+3} on PDF 136.

## Conventions to add

- Hand labels of displays: (†), (††), (†'), (*), (**), written `\tag{\dagger}`, `\tag{\dagger\dagger}`,
  `\tag{\dagger'}`, `\tag{$*$}`, `\tag{$**$}`; a named label `\tag{\textit{Volumsformel}}`.
- A recurring hand label gets an xml:id with the printed page (…-eq-dagger-77).
- Distances written by juxtaposition (`ab`, `a_n b_n`, `p_1p_2\cdots p_{n+1}` for volumes) are kept
  as printed, with no operator.
- The "=|=" not-equal sign is written `\neq`.
- Ditto marks in tables: `\text{”}`.
