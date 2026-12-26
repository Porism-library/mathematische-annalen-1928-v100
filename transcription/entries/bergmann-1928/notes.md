# Notes: bergmann-1928

Stefan Bergmann, *Zwei Sätze über Funktionen von zwei komplexen Veränderlichen*, printed
pages 399–410, PDF 405–416. The entry fills its pages from the head of PDF 405 to
"(Eingegangen am 30. 7. 1927.)" at the foot of PDF 416. It shares no page with mahler-1928 or
gotzky-1928.

## What was done

- Pass 1: looked at all 12 page images and wrote `manifest.md`.
- Pass 2: took the prose from `./scan pagetext` and checked it against zooms. Read every
  display from 270–300 dpi zooms, and every doubtful glyph at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: an `introduction` (4 paragraphs), then `§ 1` and `§ 2` as sections with empty
titles. Each section has an unnumbered **Satz** (`theorem`) followed by **Beweis** (`proof`).
There are 7 footnotes, `bergmann-1928-fn-1` … `fn-7`. The run-in parts I.–V. and the cases
1., 2. in the first proof are plain paragraphs that keep their printed numerals.

## Numbering

Equation (1) stands in footnote 1, and `fn` admits no `md` (validation refused it).
PreTeXt's count could therefore never match the printed labels, so **every display is
hand-labelled** with `\tag{…}` and none has `number="yes"`. Labels: (2)–(61), plus (6a),
(6b), (7a), (7b) and (11*) (`\tag{11*}`, id `bergmann-1928-eq-11star`). Every reference is
an `xref` with `text="custom"` and the printed label. For a display of several lines with
one label, the `\tag` goes on one `mrow`: the first line, except (49), whose label stands at
its second line.

- (1), in footnote 1 (PDF 406), is set inline in the footnote, with "(1)" after it, and a
  comment says so. The references "Reihenfolge (1)" and "Anordnung (1)" point to the
  footnote.
- Footnote 5's two-line display (PDF 414) is also inline (two `m`), with a comment.

Display count per page: in the file, displays (`md`) per PDF page are 406: 4 (+1 in fn,
inline), 407: 5, 408: 6, 409: 6 ((15)+(16) and (18)+(19) are each one `md` of two lines),
410: 5, 411: 7, 412: 6, 413: 8, 414: 2 (+1 in fn, inline), 415: 8, 416: 6. These match the
pages, counting consecutive labelled lines as one display.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | section N.1 of this chapter | bergmann-1928-sec-1 |
| § 2 | section N.2 of this chapter | bergmann-1928-sec-2 |

The two references to "§ 1" (PDF 414, 415) are `xref text="custom"` "§ 1". The "§ 5" and
"§ 2" in the text belong to cited works and stay plain.

## Page references

- "vgl. S. 399f." (PDF 412) is `xref text="custom"` to the paragraph that defines
  a_{νμ} (`bergmann-1928-p-a`, PDF 405–406).
- "Fußnote ⁷) (S. 410)" (footnote 1, PDF 406): both parts link to `bergmann-1928-fn-7`.
- "(S. 180)" (PDF 409) is a page of the cited work, so it is plain text.

## Looks wrong in the original (kept as printed, each zoomed)

- PDF 409, (18): the last term is a₁ā₂Ā. In (19) it is ā₁a₂Ā. Comment "As printed".
- PDF 413, (42), first line: the upper limit of the inner sum is "ρ, σ) = ∞", with no opening
  parenthesis. The absolute value |…| has no exponent ² (compare (41) and (45)).
- PDF 413, "Bezeichnet man Σ _{νμ}O_{νμ,ρσ}Ō_{νμ,ρ'σ'} mit A…": the k before the subscript
  νμ is missing (`{}_{\nu\mu}`).
- PDF 412, (39), first line: "O_{νμ nm}" has no comma (elsewhere O_{νμ,nm}).
- PDF 408: "𝔅₁ < 𝔅₂ < … 𝔅_l < … < 𝔅" has no "<" before 𝔅_l. "In 𝔅₁ nehme man" has the
  subscript 1, not l (600 dpi).
- PDF 416: "für λ_{νρ}", where λ_{νμ} is meant.
- PDF 416: "(d. h. es wird:" opens a large parenthesis that is never closed.
- Spellings kept: "Hartogschen" (PDF 414, beside "Hartogsschen" on PDF 412), "auswählt
  werden" (PDF 408), "in jeden inneren von 𝔅" (PDF 414), "auf einem Kreisbereich abbildet"
  (PDF 416), "Ableitung Formeln" (PDF 416), "mit endlichen ∫∫∫∫" (PDF 412), and lower-case
  h(X, Z) in III, then H(X, Z) (PDF 410).

## Faint or broken marks (sensible reading, with a comment)

- PDF 405: "Ir der vorliegenden Arbeit", a broken n, transcribed "In".
- PDF 408, (11): the subscript of the integral is a small, damaged mark, read as 𝔅. The
  sense requires it, and the companion relation (12) and the last display on the page are
  over 𝔅.
- PDF 411, IV.: "φ_{νu}". The subscript prints as u, μ's descender missing, so it is read as
  φ_{νμ}. A reviewer may prefer to keep "u" as printed.
- PDF 410, (24) and (25): the labels' opening parentheses are lost at the scan's margin.

## Judgments for the reviewer

- 𝔎 (Kreisbereich) is written `\mathfrak{K}`. The survey's OCR read it as "ℜ/X". Its shape
  next to "Kreisbereich" (PDF 405 bottom) is a Fraktur K.
- Integration domains alternate between 𝔅 and 𝔎 from display to display. Each was zoomed,
  and they are transcribed as printed. Note (24) over 𝔅 but (23) over 𝔎, (45) over 𝔎 but the
  "zweite Faktor" (PDF 414) over 𝔅.
- θ in (29)–(31) (PDF 411) is the closed form, so it is `\theta`, not the looped ϑ of the
  conventions.
- The looped ρ in (42) ff. and λ_{νρ} is plain `\rho`, following the clarity rule.
- K in (51), (53) (PDF 415) is an upright sans-serif capital, `\mathsf{K}`, distinct from
  k_{νμ} of § 1. The lower-case o_{νμ,nm} of § 2 differs from the capital O_{νμ,nm} of § 1,
  and both are kept.
- 𝔳 (Fraktur v, the vectors of § 2) is `\mathfrak{v}`. The inner-product star is `\ast`.
- In (3), (50), (51), (52) the letters are α (open with horns), while a_{νμ} elsewhere is
  Latin a. a₁, a₂ in (13)–(20) are Latin a.
- "=|=" (an equals sign with a vertical stroke, (6b), (7b)) is `\neq`, with a comment.
- The four integral signs are `\iiiint`, and "limes" is `\operatorname*{limes}`. No macros
  were added to `main.ptx`.
- Footnote marks inside displays: mark ²) stands after the comma of the unnumbered display
  on PDF 406. The `fn` follows the `md`, with a comment.
- The acknowledgement to Hammerstein stays the fourth paragraph of the introduction. The
  date of receipt is a final paragraph of § 2.
- The byline has no "Von … in Berlin". It is recorded in a comment.

## Conventions to add

- θ (closed) vs ϑ (looped): bergmann-1928 prints the closed θ (PDF 411). Write `\theta`
  there and `\vartheta` only for the looped form.
- ρ: write `\rho` for the looped form of this typeface (bergmann-1928, PDF 413).
- "=|=" (the old not-equal sign) is written `\neq` (bergmann-1928, PDF 407).
- The fourfold integral (four separate ∫ printed close together) is written `\iiiint`.
- "limes" with a limit beneath is written `\operatorname*{limes}_{…}`.
- A display inside a footnote is set inline (`fn` admits no `md`), with a comment.
- Upright sans-serif K in bergmann-1928 (PDF 415) is written `\mathsf{K}`, like the P of
  jarnik-1928.
