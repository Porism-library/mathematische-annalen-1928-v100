# Notes: baldus-1928

Richard Baldus, *Zur Axiomatik der Geometrie. I. Über Hilberts Vollständigkeitsaxiom*,
printed pages 321–333, PDF 327–339. File: `source/entries/baldus-1928.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: transcribed the prose from the OCR, checked line by line against 300-dpi zooms
  (600–800 dpi for damaged letters, subscripts and footnote numbers). The entry runs from
  its title on PDF 327 to "(Eingegangen am 27. 9. 1927.)" on PDF 339; the next entry
  (schmidt-1928) begins on a fresh page, PDF 340.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- 16 sections (printed "1." to "16."), `<title/>`, ids `baldus-1928-sec-1` … `-sec-16`.
- 26 footnotes, `baldus-1928-fn-1` … `-fn-26`, as printed.
- 7 `theorem` and 1 `axiom` (see judgments).
- Displayed formulas: none on any page (PDF 327–339), and none in the file. No figures, no
  tables, no new macros.
- Page comments: page 321 (PDF 327) to page 333 (PDF 339), all 13.

## Judgments for the reviewer

1. **Footnote 1 on the title** (PDF 327). PreTeXt allows no footnote in a title, so it is
   placed at the start of No. 1, before "Das".
2. **Footnote 11 on the heading "Vollständigkeitssatz"** (PDF 330). Moved to the start of the
   theorem's statement for the same reason.
3. **Italic statements set off as paragraphs** (PDF 329, 330, 331, 334, 335) are `theorem`s
   without titles, per the standing rule. PreTeXt adds "Satz n" headings the original does not
   print. The spaced run-in heads "Vollständigkeitssatz" (PDF 330) and "Verschärfter
   Vollständigkeitssatz" (PDF 332) are theorem titles. "Verschärftes Vollständigkeitsaxiom"
   (PDF 333) is an `axiom` with that title. Inside these statements the original sets a few
   things upright (axiom labels "I, II, III 1–4, V 1", "(Nr. 4, I–IV)", parentheses). PreTeXt
   sets the whole statement in italics, a typographic difference.
4. **Italic sentences inside running paragraphs** are `<em>`. One example is No. 4's "Diese
   Axiomgruppen I bis IV liefern … die absolute Geometrie." (PDF 329), which is a definition
   but is not set off. Where the original sets axiom labels upright inside such a sentence,
   the `em` is broken around them (PDF 329, 331, 338).
5. **Hilbert's axiom quoted in No. 2** (PDF 327): the page prints a closing „“" after
   "erfüllt sind." but no opening mark. The `<q>` begins at "V 2 (Axiom der
   Vollständigkeit)", where Hilbert's text begins, so the build supplies an opening mark the
   page lacks. This is recorded in a comment.
6. **Quotation containing footnote 25** (PDF 338–339): PreTeXt allows no `fn` inside `q`, so
   this one quotation uses `<lq/>` … `<rq/>`.
7. **Footnote numbers in footnote 1** ("Anmerkungen ²³), ²⁴), ²⁶)", PDF 327): the superscripts
   are blurred. 24 is clear. 23 and 26 read so, and they fit: notes 23, 24 and 26 are the ones
   about Finsler, Bernays and Baer, whom footnote 1 names as the reason for the additions. They
   are linked as `xref`s to fn-23, fn-24 and fn-26.
8. **"Satz von Nr. 8"** (PDF 335): the page clearly prints 8, which fits (the sharpened
   theorem of No. 8). Linked to sec-8.
9. **Cited titles**: quoted book titles, including the short forms „Grundlagen“ and „N. G.“,
   are `<pubtitle><q>…</q></pubtitle>`, and articles are `<articletitle>`, following
   conventions.md. Weyl's „Philosophie der Mathematik und Naturwissenschaft“ is marked as an
   article title, being his contribution to the *Handbuch der Philosophie* (pubtitle).
   "Crelle 137" is pubtitle "Crelle". "Sammlung Göschen" (a series) is left plain.
10. **Letter-spaced name** "Fraenkel" in footnote 22 (PDF 337) is `<em>`. The spaced
    "Karlsruhe" of the closing place line (PDF 339) is left plain, as the period's usual
    setting of a place line.

## Damaged letters read at their sensible reading (comment in the file at each)

- PDF 327: "Sy‿em" → System (body, No. 2); "Ms‘hematikertagung" → Mathematikertagung
  (fn 1, OCR only); "1?28" → 1928 (fn 1).
- PDF 328: year "192€" → 1926 (fn 4; Math. Zeitschr. 25); "Euk‿dischen" → Euklidischen
  (fn 5); a stray point in "Gerade.(Ebenen)" dropped (fn 6).
- PDF 329: "H‿rt" → Hilbert; "Stelie" → Stelle (broken l).
- PDF 330: "Nu‿l", "i‿t", "Kc‿rdinate", "a‿ch" → Null, ist, Koordinate, auch.
- PDF 331: "hyperbclische" → hyperbolische (fn 12, broken o); "V‿rlesungsbemerkung".
- PDF 333: "Din‿e" → Dinge (axiom statement); "Ebene‿" → Ebenen.
- PDF 335: "Bezichungen" → Beziehungen (fn 18, broken e); "A_n. …" read as
  A_n, … (the page shows a point after A_n).

## What looks wrong in the original (kept as printed)

- PDF 327, fn 1: "B. Baer" (elsewhere R. Baer). Zoomed at 800 dpi: the page prints B.
- PDF 327: the missing opening quotation mark before Hilbert's axiom (judgment 5).
- PDF 330: in "Den durch die (X, Y)-Ebene" the X is upright (wrong font), the Y italic. It is
  written as italic `(X, Y)` like the others, with a comment, since it is the same symbol.
- PDF 337: "Wenn die Axiome A, non B, C ..., N" has no comma after C (the first statement of
  the same form has one). Kept as printed with a comment.

## Not misprints (OCR errors corrected from the image)

fn 4 pages "683—713" (OCR 688—718); fn 21 "S. 144" (OCR "S. 14"); fn 2 "S. 23"; fn 17
"Crelle 137"; fn 15 "einer Geraden h" (OCR "k"). The OCR's gaps in fn 15–18 (PDF 334–335) were
all read from the image.

## Conventions to add

- Numeric ranges printed with a long dash ("I—IV", "III 1—3", "S. 683—713", "S. 72—73") are
  written with `<ndash/>`. Parenthetical dashes are written with spaced `<mdash/>`.
- Hilbert's axiom labels ("I 3", "II 4", "III 1—4", "V 1") are plain text, not mathematics.
- When a footnote falls inside a quotation, use `<lq/>`…`<rq/>` in place of `<q>`.
- Quoted titles: `<pubtitle><q>…</q></pubtitle>` / `<articletitle><q>…</q></articletitle>`,
  including abbreviated quoted titles such as „N. G.“.
- Spaced (gesperrt) words in the prose, such as names, are `<em>`.

## Renumbered divisions

None: the sections keep their printed numbers 1–16.

## References outside the entry

The article cites Hilbert's axioms (I 1 … V 2) and other works, none of them entries of this
volume, so there are no `XREF` comments. All internal references ("Nr. n", "Anm. 16", the
footnote numbers in fn 1) are `xref`s.
