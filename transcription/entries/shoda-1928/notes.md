# Notes: shoda-1928

Kenjiro Shoda, *Über die Automorphismen einer endlichen Abelschen Gruppe*, printed pp. 674–686, PDF 680–692.
The file is `source/entries/shoda-1928.ptx`. The entry begins at the title on PDF 680 and ends at "(Eingegangen am 7. 2. 1928.)" on PDF 692. The neighbouring entries do not share these pages.

## What was done

- Pass 1: read the OCR of PDF 680–692 and looked at each page image. The manifest is `manifest.md`.
- Pass 2: transcribed the prose from the OCR, checked it line by line against 300-dpi zooms. All the mathematics was read from zooms, at 600–1200 dpi where it was dense: the matrices, the exponents, the relation signs, the Fraktur letters and the bars. Zooms are in `zoom/`.
- Pass 3: `./scan validate` passes for the whole book ("validation: clean", every reference has its target).
- No macros were added to `main.ptx`. There are no figures.

Displays per page, checked against the file:

| PDF page | displays |
|---|---|
| 682 | 4 |
| 683 | 2 |
| 684 | 3 |
| 685 | 4 |
| 686 | 3 |
| 687 | 3 |
| 688 | 2 |

The (1a)/(1b) and (2a)/(2b) pairs are each one display of two rows, and so are (I)/(II).

## Structure and markup decisions (for the reviewer)

- **Byline.** "Von Kenjiro Shoda in Göttingen." is `<author>Kenjiro Shoda</author>`, with the byline kept in a comment.
- **Sätze and Hilfssätze.** These are `theorem` (Satz 1, 2, 2a, 3–8) and `lemma` (Hilfssatz 1–4). Each has its printed label as its `title`, following hopf-1928 and ore-1928. Satz 2a and the four Hilfssätze between Satz 3 and Satz 4 mean the shared counter cannot match the printed numbers. A reference reads "Satz <xref text=custom>7</xref>".
- **No "Beweis" headings.** The page never prints one, so every argument is plain paragraphs (scans.md).
- **Display labels.** § 2 restarts the display numbering ((1a), (1b), (2a), …, and (I)–(III) inside Satz 3). So every display label is a hand `\tag`, and none uses `number="yes"`.
- **(1a)/(1b) and (2a)/(2b).** Each pair is printed on one line, "(1a) p^dP = 0 bzw. (1b) F_dP = 0". Each is set as two tagged rows, with "bzw." at the end of the first row, so that both labels can be link targets. This is a typographic change (PDF 684, 685).
- **Properties I.–XII. of § 2.** They are printed upright, as run-in Roman numerals with no heading word, and cited as "vgl. VI, § 2". They are paragraphs with ids `shoda-1928-s2-prop-I` … `-XII`, cited by `xref text="custom"`. They are not theorem-like blocks, because the page does not set them as statements (PDF 686–688). A reviewer may prefer `fact` blocks with Roman titles; the xsl supports that.
- **Conditions (𝔞₁)–(𝔞₄).** These run in one paragraph (PDF 686). PreTeXt cannot give an id to a run of text, so the later citations "(vgl. (𝔞₁))" are plain text, not links.
- **"A." and "B." of § 2.** These run-in parts are never cited, so they stay as words of their paragraphs (PDF 686, 687).
- **Satz 7 (A) and (B).** These are paragraphs inside the statement with ids `shoda-1928-satz-7-A`, `-B`. The proof's "(A)", "(B)" link to them.
- **Footnote 5.** It sits on the heading of § 1, "Automorphismen.⁵)", and is moved to the end of the first sentence of § 1 (PDF 682).
- **Footnote 16.** It sits on "Satz 7¹⁶).", and is moved to the first word of the statement, "Die Automorphismengruppe" (PDF 690). PreTeXt allows no footnote in a title.
- **Matrices in footnotes 2, 10, 12, 13.** The matrices of footnotes 10 and 13 are set on lines of their own. They are all inline `m`, because a footnote holds no display (PDF 680, 685, 686, 689).
- **Page break inside a word.** "fest-/lassen" (PDF 690/691) is joined, with the page comment inside the word.
- **The Strahl notation.** In {𝔬, 𝔠|𝔯} and {𝔬|𝔠|𝔯} the page underlines the part after the comma (or after the brace), and the bars stand on that underline. This is written `\{\mathfrak{o}, \underline{\mathfrak{c}|\mathfrak{r}}\}`. The plain Strahl {𝔬, 𝔠} has no underline on the page and none in the file (PDF 688 onwards).

## Glyph readings a reviewer should check

- **κ (printed ϰ)** is written `\kappa` throughout.
- **Old not-equal sign.** In κ ≠ λ (PDF 684), n_κ ≠ 0 (PDF 688, 692), 𝔙 ≠ 𝔈, 𝔚 ≠ 𝔈 (PDF 690) and κ ≠ e, λ ≠ 1 (fn. 16), the sign is a heavy cross: a vertical stroke through a thick bar. At 1200 dpi the bar is visibly thicker than the stroke, which is the old "=|=" form, so it is written `\neq` (scans.md). The OCR reads it as "+".
- **(4b), PDF 688.** "P ≡ (…) (mod. 𝔯̄₁*)". The relation sign is a solid block, taller than the page's "=", and is read as ≡.
- **ℭ and 𝔈.** Fraktur C (ℭ, the group of Hilfssatz 2 to Satz 6) and Fraktur E (𝔈, the unit group) are told apart by the cross-stroke of 𝔈, read on zooms. The 𝔈 readings are: Satz 6 "𝔙 ≠ 𝔈, 𝔚 ≠ 𝔈", the proof's "𝔜 − 𝔈", "𝔜 = 𝔈", "gleich 𝔈", fn. 14 and 15 (PDF 690), and "𝔐_ρ = 𝔈" and "kein Faktor von 𝔗̄ gleich 𝔈" (PDF 692). The sense agrees throughout, since 𝔈 is the group whose only element is E (fn. 13, 14).
- **ℜ** (normal subgroup, Fraktur R with its right leg) is `\mathfrak{R}`, not `\Re`. On PDF 681 it could be mistaken for 𝔑.
- **𝔰** (ideals 𝔰₁, 𝔰₁₂⁽¹⁾, 𝔰̄_κ) is Fraktur s, x-height with no descender, so not 𝔷. It matches the normal subgroups 𝔖 built from it (PDF 686–692).
- **fn. 9 (PDF 685), "wo 𝔯_κ* bzw. 𝔯̄_κ*".** The subscript is too small to tell an italic x from ϰ. It is read as κ, the running index. In fn. 13, by contrast, the subscript of 𝔯_x is clearly Latin x, from the matrix entry x.
- **ρ (PDF 692).** The superscript and subscript in "𝔪^ρ = 0", "𝔐_ρ" and fn. 18 "P^ρ = 0, ρ ≦ 2^σ" are written `\rho`.
- **VI, PDF 687.** In the exponents of χ(𝔰₁) and χ(𝔰₁₂⁽¹⁾) the subscripts of n are at the limit of the scan. Read as (2n₁+n₂+⋯+n_e)(n₂+⋯+n_e) and (n₁+⋯+n_e)(n₂+⋯+n_e). These agree with counting the free entries of R₁₁, R₂₁ in (3a), but that count was not used to settle the reading.
- **(3), PDF 683.** The exponents e₁−e₂, e₁−e₃, e₂−e₃ of the lower entries are very small. They were read on a 600-dpi zoom and agree with condition (2).
- **The upright P in "Automorphismus P⁻¹" (PDF 683).** It is written as the italic P, the same matrix, with a comment.

## Faint or broken marks, kept at their sensible reading (comments in the file)

- fn. 9, PDF 685: "Restk  ssenring". The letters "la" did not print; written "Restklassenring".
- fn. 9: nothing is printed after "Die Schreibweise". Kept as printed; the arc sign was presumably meant.
- PDF 686: in the series "𝔯̄_e, 𝔯̄_{e−1}, …, 𝔯̄₁" the first letter did not print, only its bar and subscript. Supplied, with an `UNREADABLE` comment.
- PDF 688: "vom Ring" is damaged ("vc."); written "vom".
- fn. 7, PDF 684: a raised dot between "wird" and "als"; not transcribed.
- fn. 16, PDF 690: "Reihe" has lost the ascender of its h and looks like "Reine"; written "Reihe".
- PDF 691: "ℜ₂, ℜ₃, . . , ℜ_e" shows only two dots; written `\dots`.

## What looks wrong in the original (kept as printed)

- PDF 682: "𝔄₁ + 𝔄₂ + … 𝔄_n", with no "+" before the last term.
- PDF 683 (Satz 1): "jedes Element des Automorphismenring", without the genitive s.
- PDF 684: "wo ψ(m) die Ordnung von 𝔊(m, p^e)". The small exponent e is present on the page (zoomed); the sense suggests 𝔊(m, p).
- PDF 685: "𝔯_d* = 𝔯₁⌢𝔯₂⌢… 𝔯_d", with no arc before the last member.
- PDF 685: "die Bedingung (2b) mit A F_d R_r = 0 identisch". The letter is an italic A (confirmed at 900 dpi), where B would be expected.
- PDF 686: "Daraus folgt (I) … Damit ist (II) bewiesen" (confirmed on zoom).
- PDF 688: "eine Gruppe 𝔊. die wir", with a full stop for a comma.
- PDF 688: "da h_{κλ} mod. p^μ zu nehmen ist" (not p^{e_μ} as in Satz 1).
- PDF 690 (Satz 7): the second series ends "= ℜ_d*", without the bar it has on PDF 691.
- PDF 691: "𝔊(n_κ p)", with no comma.
- PDF 691: "von der Ordnung χ(𝔱₁) (vgl. III, § 2)". The order is given in VI, but III is what the page prints.
- PDF 692: "χ(𝔰̄)", without a subscript.
- PDF 692 (Satz 8): "dann und nur aunn auflösbar" ("aunn" for "dann", confirmed on zoom).

## Conventions to add

- Krull's composition sign, a small raised arc between the members of a series (𝔯₁⌢𝔯₂⌢…): `{}^\frown`.
- The underlined Strahl notation {𝔬|𝔠|𝔯}: `\{\underline{\mathfrak{o}|\mathfrak{c}|\mathfrak{r}}\}`.
- κ printed in its looped form ϰ: `\kappa` (krull-1928 also writes `\kappa`).
- The old not-equal sign (a heavy cross, a stroke through a double bar, which the OCR reads as "+"): `\neq`.
- "(mod. x)" with the printed full stop: `(\text{mod.}\ x)`. On PDF 688, "(mod 𝔯)" has no full stop and is written so.
- Fraktur 𝔈 (with a cross-stroke) and ℭ (without one) are distinct letters; read each on a zoom.

## Renumbered divisions

None. §§ 1–4 are sections numbered 1–4, as printed.

## References to other entries

None. The Krull works cited (Sitzungsberichte Heidelberg 1926; "Krull a. a. O.") are not krull-1928 of this volume.
