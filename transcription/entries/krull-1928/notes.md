# Notes: krull-1928

W. Krull, *Galoissche Theorie der unendlichen algebraischen Erweiterungen*, printed pages
687–698, PDF 693–704. Transcribed into `source/entries/krull-1928.ptx`.

## What was done

- Pass 1: read the OCR text (`./scan pagetext 693 704`) and every page image. The manifest
  is in `manifest.md`. The entry runs from its title at the head of PDF 693 to "(Eingegangen
  am 28. 12. 1927.)" on PDF 704; jarnik-1928 begins on PDF 705, so no page is shared.
- Pass 2: the prose comes from the OCR checked against 300-dpi zooms of every paragraph. The
  mathematics was read from the zooms, at 600 dpi where it was dense (superscripts in § 3,
  products in § 4, not-equal signs, the doubled "Satz 4", the misprints). Zoom box
  coordinates were taken from `./scan lines` (points × 150/72), since the page preview is
  scaled.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- No macros were added. There are no figures or tables.

## Counts (as transcribed)

- Divisions: an introduction plus §§ 1–4 (`krull-1928-sec-1` … `-sec-4`), numbered 1–4 by
  PreTeXt as printed.
- Displays: one, on PDF 695 (equations (1) and (2), one `md` with two numbered `mrow`s).
  Every other formula in the article is run into the text.
- Blocks: theorem ×16 (Hauptsatz 1–3, Satz 1–12, plus the second "Satz 4"), lemma ×2
  (Hilfssatz 1–2), definition ×3, axiom ×1, fact ×1.
- Footnotes 1–16 (`krull-1928-fn-1` … `-fn-16`).

## Numbering (reviewer: please check)

- **Three printed series (Satz / Hauptsatz / Hilfssatz), one PreTeXt counter.** Same
  situation as gotzky-1928. The house XSL numbers all theorem-like blocks on one counter, so
  the numbers in the headings PreTeXt prints do not match the printed numbers. Each block
  carries its printed label in an `<!-- Original: ... -->` comment. The Hauptsätze also
  carry the title "Hauptsatz 1/2/3", so the reader still sees the printed name. Every
  reference in the text keeps the printed words, with the number as a custom-text `xref`
  ("Satz <xref text="custom">2a</xref>"). The unheaded italic definitions, the postulate and
  the fact are marked up as blocks (standing rule 8), so they also take numbers from the
  counter. **Conventions to add:** a book-wide rule (or an XSL extension like the
  Roman-numeral one) for articles that number Satz, Hauptsatz and Hilfssatz separately.
- **The printed "Satz 4" appears twice** (PDF 699: "Der Raum Γ ist kompakt"; PDF 700, between
  Satz 6 and Satz 7: the convergent infinite product). Confirmed at 600 dpi. Kept as
  printed: the second has the id `krull-1928-satz-4b`, and its Original comment says it is
  the second one. "braucht man Satz 4" in the proof of Satz 6 points to the first (the
  compactness), which is what the argument needs.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 695: "nämlich den größten Unterkörper von 𝔎," where 𝔘 is presumably meant.
- PDF 701: "Untergrugpe" (a misprint for "Untergruppe").
- PDF 701: "wenn 𝔃 (im Sinne von § 3) durch ein einziges Element erzeugt wird": the Fraktur
  field letter is printed where the group Z seems meant.
- PDF 703: "des in 𝔃p_i^{r_i} enthaltenen 𝔃p": the 𝔃p has no index or exponent.
- PDF 704: Satz 12 says "ideale direkte Punktzerlegung" where the proof says
  "Produktzerlegung".
- PDF 699: the superscript in γ_i^{(k)} is an italic k (it has an ascender), while the
  running index beside it is a Greek κ: "(κ = 1, 2, …, r_i)". Both are kept as printed.
- PDF 693, footnote 1: the Steinitz reference reads "J. f. Math. 130 (1908), S. 167–308" in
  worn bold type. The paper is usually cited as vol. 137 (1910), 167–309, so the "0" and the
  last "8" could be a blurred 7 and 9; "1908" also disagrees with 1910. I transcribed what
  the zoom shows (comment in the file). **Reviewer: check the volume, year and last page on
  the scan.**

## Judgments (with PDF pages)

- **Old not-equal sign → `\neq`** (PDF 696 ×1, 697 ×1, 698 ×1, 702 ×1, 704 ×2). The sign
  prints like a heavy "+" (the old =|= form, worn). Every place needs "≠" by its sense:
  γ_𝔈 ≠ δ_𝔈 for distinct points, δ ≠ ε, 𝔘_1 ≠ 𝔘, k ≠ i. There is a comment at each place.
  **Conventions to add:** "old not-equal (prints like a heavy plus): `\neq`".
- **Footnote 7, mark printed twice** (PDF 696, after "Umgebungsaxiom B." and after "C."): its
  text speaks of both b) and c). The note is attached to the first mark, and a comment
  records the second.
- **Footnotes 1 and 2 are each cited a second time** (PDF 695: "zu unterscheiden ¹)",
  "Dedekind ²)"). These are custom-text `xref`s "1)" and "2)" to the footnotes.
- **Footnote 4** is marked inside display (1), after its comma. A display holds no
  footnote, so the note hangs right after the display.
- **Footnotes on headings**: fn 11 (§ 3 title) and fn 13 (§ 4 title) hang on the first
  words of their sections.
- **Footnotes 7 and 13** have several paragraphs on the page; they run on as one, since `fn`
  holds no `p`.
- **Displays (1), (2) are underlined** on the page; written as `\underline{...}`.
- **Unheaded italic statements → blocks**: "volles System von Erzeugenden" (definition, PDF
  698), the definition of distance (PDF 700), "verschärftes 1. Gruppenpostulat" (axiom, PDF
  701), the fact about generators (fact, PDF 701), "idealzyklischer Normalkörper"
  (definition, PDF 703). Upright definitions with italic terms ("direktes Produkt",
  "ideales direktes Produkt", the convergent infinite product) stay paragraphs with `<em>`.
- **Proofs** are printed without a "Beweis." heading (or with "Beweis" run in as an
  ordinary word), so they are plain paragraphs, not `proof`. The case letters a), b), …
  are kept as text.
- **Satz 2's list a)–d)** is an `ol` with `marker="a)"`.
- **Greek letters**: ε as `\varepsilon` (conventions). κ and ρ are written `\kappa`,
  `\rho`: the plain forms, though the page prints ϰ-like and looped ϱ glyphs. ν in
  "ν endlich" (PDF 703) comes to a point at the bottom: `\nu`.
  **Conventions to add:** "κ, ρ: plain `\kappa`, `\rho`".
- **Fraktur Z** (printed like a "3") is `\mathfrak{Z}`. The notation 𝔃p^r and Zp^r ("cyclic
  field / group of order p^r") is written as the letter followed by p^r, as printed.
- **Blurred subscripts read from the run**: 𝔃 = 𝔃_{p_1}·𝔃_{p_2}·𝔃_{p_3}·… (PDF 703, top line),
  and 𝔃p^{n_1}, 𝔃p^{n_2} (n_2 ≧ n_1) (PDF 703). The footnote-size subscripts in footnote 14
  (PDF 703) look like "e"; they are read as a tiny Fraktur 𝔈, matching Z_𝔈 = H_𝔈 in the
  text that the footnote is attached to.

## Faint or broken marks (kept at their sensible reading, each with a comment)

- PDF 695 "besteht, die", PDF 697 "endlich ist, daß", PDF 703 "enthält, dessen": the mark
  looks like a period, and is read as a comma.
- PDF 696 footnote 6: "schließe" is worn ("scnueße" on the page).
- PDF 700, Satz 6: the closing bar of |γ^{(k)} − γ^{(l)}| is broken, and only its top shows.
- PDF 701, the fact: "die" with a broken d (reads like "lie").
- PDF 702: specks before "kommutativ" and before "𝔎_1", ignored.
- OCR errors corrected without comment: "achon" → schon, "Umgebungsbegrifis" →
  Umgebungsbegriffs, "Wohlordnunyssatzes" → Wohlordnungssatzes, "brancht" → braucht,
  "behlüssen" → Schlüssen, "nsemals" → niemals, "Zst" → Ist, "vermötteln" → vermitteln,
  "sdeal-zyklisch" → ideal-zyklisch, "Hausdorfischen" → Hausdorffschen, "ayklischen" →
  zyklischen, "bestimmie" → bestimmte, and others; each was checked on the zoom.

## References

- References to Dedekind's paper ("D. § 6", "D. § 4, Satz IV") and to § 7 of Prüfer's
  *Begründung* point outside the book. Each has an `<!-- XREF: ..., not in this book -->`
  comment.
- No reference to another entry of the volume.
- Inside the entry: §§ as custom-text xrefs ("§ 3"), equations (1)/(2) as plain xrefs (they
  are auto-numbered 1 and 2, as printed), and "Anm. 13)" as a custom-text xref to footnote 13.

## Renumbered divisions

None: §§ 1–4 keep their printed numbers.

## Conventions to add

1. Old not-equal sign (prints like a heavy "+"): `\neq`.
2. κ, ρ written as the plain `\kappa`, `\rho`.
3. A rule for separately numbered Satz / Hauptsatz / Hilfssatz series in one article.
