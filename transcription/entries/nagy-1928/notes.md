# Notes: nagy-1928

Julius v. Sz. Nagy, "Über die charakteristischen Zahlen einer Kurve vom
Maximal-Klassenindex", printed pp. 164–178, PDF 170–184.

## What was done

- Pass 1: read every page (PDF 170–184) with the OCR text beside it; manifest in
  `manifest.md`.
- Pass 2: `source/entries/nagy-1928.ptx` written from the OCR text, checked sentence by
  sentence against 250–300 dpi zooms of every paragraph (zooms in `zoom/`). Mathematics read
  from the zooms, dense places (PDF 174, 176, 178) at 375–500 dpi. Page comments at every
  printed page start (164–178).
- Figures: Fig. 1 (PDF 174) and Fig. 2 (PDF 182) cropped with `./scan crop` as
  `assets/nagy-1928-figure-1` and `-2`, each with a `description`; not redrawn.
- One macro added to `source/main.ptx`: `\arc{#1}` = `\overset{\frown}{#1}`, for the arc
  printed over a pair of points (Elementarbogen \arc{AB}).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- 10 sections, 4 theorems (I–IV), 2 figures, 10 footnotes, 9 unnumbered displays
  (PDF 170: 1, 171: 1, 177: 2, 178: 2 multi-line systems, 179: 1, 180: 2), no numbered
  equations. Each page's display count matches the file.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| 9. Algebraische Kurven vom Maximal-Klassenindex (PDF 184) | 10 | nagy-1928-sec-10 |

The article prints "9." twice (PDF 182 and PDF 184; checked on the zoom). Sections 1–9 keep
their printed numbers. No reference in the entry points to the second § 9. Nothing in the
next entry (nagy-1928-2) points to it as far as its first page shows (its footnote 2 cites
the article as a whole, "Math. Annalen 100, S. 164").

## Judgments for the reviewer

- **Footnote 1 on the title** (PDF 170): PreTeXt allows no footnote in a title, so it is
  attached after the first word of § 1 ("Unter"), with a comment.
- **Theorems I–IV** have no heading word in the original (just "I.", "II.", … and italic
  statements). They are `theorem` blocks titled with the bare numeral, as the standing
  rules say. The statement of I runs across the page break PDF 170/171 and includes its
  display. IV runs across PDF 176/177.
- **References "Satz I", "Satz IV", "nach § 4", "(Fig. 1.)", "(Fig. 2)"** are `xref`s with
  `text="custom"` to the theorem, section or figure, and the word "Satz" stays plain text.
- **Arcs**: the arc over two letters is written `\arc{AB}`. Where a prime follows and the
  arc covers only the letters before it (PDF 171 "AS′", PDF 174 "A₁A₂′"), the arc is set
  as printed: `\arc{AS}'`, `\arc{S'B}`, `\arc{A_1A_2'}`. Arcs appear only where the page
  prints them. "ASB", "AS′B", "AB" (the Stützgerade, PDF 173; "Bogen AB der Kurve Γ",
  PDF 183) are printed without an arc and are written without one.
- **Old not-equal sign** under the two sums (PDF 178), "=" with a vertical stroke, is written
  `\neq` (scans.md: an old sign with a modern equivalent), with a comment.
- **Section 3's title** (PDF 172): the bold Greek letters read "γ, δ, ε". The bold δ looks
  a little like σ at 150 dpi, but the text of the same paragraph has δ. Written `\delta`.
- **Γ** (PDF 182–183) is sloped, written `\Gamma` (conventions).
- **"Maximal-" / "index"** at a line end (PDF 171, § 2, "einer Kurve C vom Maximal-
  index"): joined as "Maximalindex", the entry's own spelling of that word (PDF 171 prints
  "vom Maximalindex" mid-line). The sense might be "Maximal-Klassenindex", but the page
  prints "index" alone on the next line.
- **Article titles in footnotes**, printed in „…“, are `<articletitle><q>…</q></articletitle>`
  as baldus-1928 does. Fn 3's comma inside the closing quote is kept inside.
- **Display line breaks**: the systems on PDF 178 are set as one `md` each, one `mrow` per
  printed line, with no alignment (the page centres the lines).

## Faint marks (kept at their sensible reading)

- PDF 175: "Gestalten" has a damaged final n that looks like "Gestalter,". Transcribed
  "Gestalten", with a comment.
- PDF 178, last line of the second system: after "(h = 1, 2, …, p)," there is a small low dot
  (",."). Taken as a speck and not transcribed. Commented.
- PDF 170: in "p₂ + 1" the plus is broken, so the OCR reads "÷". Transcribed "+".
- PDF 177: the first "C^(0)" has a broken closing parenthesis. Transcribed "C^{(0)}".

## Looks wrong in the original (kept as printed, each confirmed on the zoom)

- PDF 171, Theorem II: "Maximal-Klasssenindex" (three s).
- PDF 170, fn 2: "im folgenden mit. A. zitiert" (full stop after "mit").
- PDF 174: "Elemantarbögen".
- PDF 176: "von denen keiner Zug einen anderen umschließen kann" ("keiner Zug").
- PDF 176: "also ist r = n = n + 2p − 2" (as printed, with "n" twice).
- PDF 182: "Die Kurve C₀ eine spezielle Kurve C." (no verb).
- PDF 182: "Assymptote" (split "Assym-/ptote" at a line end).
- PDF 177: the first system "… t′ = t + 3n − 1," ends with a comma before "woraus".
  PDF 178: the line "r = r₁ + r₂ + … + r_{p+1}" has no closing comma, unlike its partner
  in the first system.
- PDF 184: the last section is numbered "9." a second time (see Renumbered divisions).
- PDF 184: "Die Kurve C hat p oder p + 1 Züge" uses C where the paragraph before names the
  curve C*.
- PDF 176, fn 7: "Acta Litt. ac. Sc." (full stop after "ac").

## Unreadable

Nothing.

## Conventions to add

- Arc over a pair of points (Elementarbogen): `\arc{AB}`, a macro `\overset{\frown}{#1}`
  added to `docinfo/macros`. The prime stays where the page puts it, inside or outside the
  arc.
- Old not-equal sign (= with a vertical stroke): `\neq`, with a comment.

## References outside the entry

The footnotes cite the author's earlier paper (abbreviated "A.") in Math. Annalen 89/90,
and works by Juel, Kneser and the author in other journals. None of them is in this
volume, so there are no `XREF` comments.
