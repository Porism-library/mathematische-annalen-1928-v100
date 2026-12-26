# Notes: segre-1928

B. Segre, *Sui moduli delle curve poligonali, e sopra un complemento al teorema di esistenza di
Riemann*, printed pp. 537–551, PDF 543–557. Italian.

## What was done

- Pass 1: read every page (OCR text from `./scan pagetext`, which is poor for this Italian article
  read as German: "è" → "&", ν → "»", etc.), wrote `manifest.md`.
- Pass 2: transcribed the whole article from 2× zooms of every text block (and 4× zooms where a
  glyph or sign needed settling), so every word and formula was read on the image, not taken
  from the OCR. Page comments at each printed page start.
- Pass 3: `./scan validate` is clean, every reference has its target. The first run warned about
  the degree sign in "n.°"; the mark is the ordinal o, so it is now written º (U+00BA)
  throughout ("n.º", "1º", "2º", "5.º"), and validation is clean.
- Counted the displays on each page against the file (table in the manifest): all agree.

## Structure (judgments to check)

- **Articles 1–9** are `section`s with empty titles; PreTeXt's numbers are the printed numbers.
- **Part headings "I." (PDF 545) and "II." (PDF 551)** stand above n.º 2 and n.º 7. They cannot
  be divisions: n.º 1 stands before "I", and a division level between chapter and articles would
  renumber the articles 2.1, … . I kept each part numeral as the `title` of the first article of
  its part (`segre-1928-sec-2` title "I", `segre-1928-sec-7` title "II"), with a comment. The
  build therefore shows "2 I" and "7 II". The parts are only ever cited in words ("prima parte",
  "seconda parte"), so no reference is lost. A reviewer may prefer another rendering.
- **Unheaded italic statements** marked as `theorem` (standing rule): thm-1 (PDF 544), thm-2
  (545), thm-3 (550), thm-4 (551, three paragraphs), thm-5 (553), thm-6 (556, two paragraphs).
  thm-5 begins in lower case ("dati comunque …") because it ends the sentence "la proposizione
  ammessa al n.º precedente, che". The italic run-in phrases in n.º 1 (PDF 543, "le curve ν-gonali
  di genere p > 1 … dipendono da N = 2p + 2ν − 5 moduli") and n.º 7 (PDF 553) stay `em` in the
  prose, because they are parts of sentences, not set apart.
- The paragraphs "1º …" and "2º …" (PDF 555) are ordinary paragraphs that begin with their labels.

## Renumbered divisions

None. (The parts "I", "II" are not divisions here, see above.)

## Footnotes

- 18 footnotes, numbered through the article. References like "Nota cit. in ²)" are `xref`s to the
  footnote, with the printed mark as the link text.
- fn 5 (PDF 544) and fn 17 (PDF 555) have two and three paragraphs in the original. They are
  joined into one, because `fn` holds one paragraph.
- fn 17 ends with a display, `n ≧ (p − ν + 2)/2.`, which is set inline (`\dfrac`) because a
  footnote can hold no display. This is the one display not written as `md`.
- fn 14 (PDF 554): the mark is printed at the end of a display ("= 2ν, ¹⁴)"). The `fn` comes right
  after the `md`, before "onde", with a comment.
- fn 18 (PDF 556): the OCR loses its last line ("segno =."), but it is on the page and transcribed.
- The references in fn 13 (to "n.ⁱ 1 e 2" of Severi's note) and the "n.ⁱ"/"n.º" inside other
  footnotes that point at Severi's or Segre's papers are left as plain text, because they are outside the book.

## Glyph readings

- ν throughout (pointed bottom, nu). σ, ω, δ, ε (`\varepsilon`, as the conventions say).
- Θ_k (sloped capital) is `\Theta`. The lower-case θ_k beside it (PDF 547, 549) is the looped form,
  `\vartheta` (as the conventions say; checked at 600 dpi, zoom `p547theta`).
- **ϱ** (PDF 549, 550: g^ϱ_ν, ν − ϱ − 1) is printed in the curly-tailed form. Following "plain,
  standard rendering", it is written `\rho`. **Convention to add.**
- Σ, Σ′, Φ, Φ′, Γ, Γ₁, Ω are sloped capitals, written as plain capitals (as the conventions say).
- Σ′ ≡ |K| (PDF 548) has three bars (600-dpi zoom `p548eq`): `\equiv`.
- All ≦/≧ were read on zooms (two bars): `\leqq`/`\geqq`. Strict signs where the page has them:
  e.g. PDF 545 "ν < p + 2", "ν > p + 2"; PDF 544 fn 4 "ν > p/2 + 1"; PDF 547 "p > 2ν − 2",
  "δ > p". PDF 555: "n ≦ (p−ν+1)/2" but "n ≧ (p−ν+2)/2" (600-dpi zoom `p555s`).
- K in n.º 7 and n.º 9 is italic K (600-dpi zoom `p552k`), although the OCR read it as "X".
- Binomials on PDF 554 are `\binom`.

## Looks wrong in the original (kept as printed, zoomed to confirm)

- PDF 548, text line 3 of n.º 4 and fn 9: "iperellitica" (single t). The same page also prints
  "iperellittica" (line "K non può essere iperellittica"), and so do PDF 543 and 546.
- PDF 550, thm-3: "serie cononica" (600-dpi zoom `p550c`), with a comment.
- PDF 551: "tenendo anche presenti i n.ⁱ 2 e 3": the argument uses n.ⁱ 2 and 5, so the "3" may be
  a misprint. It is kept, and its `xref` goes to n.º 3 as printed. **For the reviewer.**
- PDF 556, thm-6: "di questi trasposizioni" (for "queste"), with a comment.
- PDF 557: ”minime” is printed with two closing quotation marks. It is now `<q>`, with a comment.

## Faint or broken marks (kept at their sensible reading, with comments)

- PDF 546: a stray mark before "caso" ("l'altro 'caso"): left out.
- PDF 547: a speck after "a" in "a +∞": left out.
- PDF 552: the n of "n + ν − 1" is damaged. fn 11 "Op..cit.": a low speck reads as a second full stop and is left out.
- PDF 553: "tocca" and fn 13 "assai" are damaged.
- PDF 554: the mark after "di curve di Φ" is faint and read as a comma (as in the same phrase on
  PDF 552). In fn 15 a speck in "Γ·(con" is left out.
- PDF 555: the accent of "verità" is damaged.

## Spellings as printed (not misprints)

"pressocchè", "poichè", "perchè", "talchè", "affinchè" (grave accents), "un pò", "d'ordine",
"irriduttibile" beside "irriducibile", "Eppertanto", "degl'integrali".

## Typography decisions

- Letter-spaced (gesperrt) words are `em`: "dimostrata" (PDF 544), "genericamente" (thm-1),
  "somma minima", "tutti" (thm-3), "fisso", "sghembi", "somma minima", "dimensione" (thm-4),
  "definita", "trasformazioni birazionali", "qualsiasi" (thm-6). Inside theorem statements PreTeXt
  sets these upright, against the italic. In the italic phrase on PDF 553, "arbitrari" and "non
  speciale" are also letter-spaced. They are not marked twice, but a comment records them.
- "n.ⁱ" (numeri) is written `n.<m>^{\text{i}}</m>`, the "1ª specie" of fn 12 `1<m>^{\text{a}}</m>`,
  and "(k−1)^esima" of fn 6 is in math. These were chosen to avoid characters the fonts may lack.
  **Convention to add.**
- "n.º", "1º", "5.º" are written with º (U+00BA, masculine ordinal), not the degree sign.
  **Convention to add.**
- The byline "Von Beniamino Segre in Rom." is in a comment, with `<author>Beniamino Segre</author>`.
- "(Eingegangen am 19. 1. 1928.)" is a final paragraph, as kneser-1928 does it.

## Conventions to add

1. ϱ (curly rho) → `\rho`.
2. Italian ordinal o after "n." and numerals → º (U+00BA), not ° (which triggers PreTeXt's
   degree warning).
3. Superscript letters in text ("n.ⁱ", "1ª") → `<m>^{\text{i}}</m>`.
4. Unnumbered part headings that group numbered articles, where the first article stands before
   the first part: kept as the title of the part's first article.

## References to other entries

None.
