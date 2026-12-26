# Notes: wilson-1928, "Representation of Manifolds" (PDF 558–584, printed 552–578)

## What was done

- **Pass 1:** read all 27 pages, using the OCR text alongside the page images. The manifest is in `manifest.md`.
- **Pass 2:** wrote the whole entry into `source/entries/wilson-1928.ptx`, from the heading on PDF 558 to "(Eingegangen am 30. 5. 1927.)" on PDF 584. The next entry (hopf-1928) begins on a fresh page, PDF 585.
  - Prose comes from the OCR, checked against 300-dpi zooms.
  - Every formula, subscript and superscript was read from zooms, at 600–1000 dpi where the type is small.
  - Page comments `<!-- page N (PDF M) -->` are placed where each page begins. Where a word is split across a page break, the comment sits inside the word.
- **Pass 3:** `./scan validate` reports "validation: clean" and "references: every one has its target".
- No macros were added to `main.ptx`. The entry has no figures, so nothing was cropped.

## Counts

- Footnotes: 47.
- Theorems: 3. Corollaries: 5.
- Numbered statement paragraphs: 41 (1.1–1.5, 2.1–2.5, 5.1–5.6, 6.1–6.11, 7.1–7.4, 8.1, 9.1).
- Remarks: 4.
- Divisions: 3 sections and 12 subsections.
- Displays on each PDF page, all matched in the file:
  - 1 each: 564, 565, 566, 570, 572, 574, 576, 578, 579, 584
  - 2 each: 567, 575
  - 3 each: 569, 571, 580
  - 4: 581
  - 6: 582
  - none on the other pages

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Introduction | 1 | wilson-1928-intro |
| § 1 | 1.1 | wilson-1928-art-1 |
| Part I | 2 | wilson-1928-part-1 |
| § 2 … § 8 | 2.1 … 2.7 | wilson-1928-art-2 … art-8 |
| Part II | 3 | wilson-1928-part-2 |
| § 9 … § 12 | 3.1 … 3.4 | wilson-1928-art-9 … art-12 |

- The § divisions have `<title/>`. Their ids end in `-art-n`, so if `porism.section-number=printed` is turned on, the headings show "§ n".
- The Parts keep their printed subtitles as titles. The words "Part I." and "Part II." are only in the `Original` comments.
- Every printed reference to a § is an `xref` with `text="custom"` ("§ 2", "§§ 6, 7").

## Conventions to add

- **Left subscripts** (₁U_i, ₗμ₁, ₗ₊₁μ₂; PDF 579–583) are written `{}_{1}U_i^{(k)}`.
- **Run-in numbered statements** such as "(5.1) …" are paragraphs with an `xml:id`, cited by `xref text="custom"`. They are not displays and are not marked up as theorems.
- **The inclusion sign ⊂ / ⊃** (Brouwer's notation for "lies in" and "covers") is written `\subset` / `\supset`. On PDF 574, (6.6) prints the sign as a plain ">"-like glyph; it was read as `\supset` to match (2.3) on PDF 565. **A reviewer should check this.**

## Judgments a reviewer should check

- **PDF 558:** the byline footnote 1 is hung on "By an" at the start of § 1.
- **PDF 558, 559, 562, 563, 564, 576, 579, 580, 582:** some footnote marks are printed twice (3, 7, 24, 27, 13, 9, 33). Each footnote is attached at its first mark; every repeat is recorded in a comment.
- **PDF 560, remark 2:** the first display line reads `\sum_1^\infty P_i \subset \sum_1^m \omega_i`. The small indices were read at 600 dpi.
- **PDF 560, remark 4:** `m_1 \equiv 1` (≡ is printed), and the radius is read as `\frac14 k_\sigma`.
- **PDF 562:** "does not exceed 1/2^ν" and "is < 1/2^i" (PDF 563) are read as fractions.
- **PDF 566, line 23:** the subscript of the second X in "X_j, X_k, …, X_l" is lost in the print. k is supplied from the list V_ij, V_ik, …, V_il that follows, and an `UNREADABLE` comment records it.
- **PDF 569, (c) 1:** the list is printed "X_i1, X_i2, …, X_j1, X_jc_j" and is kept as printed.
- **PDF 570, (5.2):** "J_22" is read as printed.
- **PDF 571:** "Δ_γ", "Δ_γp": the glyph is the period's sloped Δ, written `\Delta`.
- **PDF 575:** "respectively in E_3": the subscript zooms to 3. One would expect E_{l+1}; it is kept as printed, with a comment.
- **PDF 581, block (a):** set as an `array` inside a left brace, with `\tag{a}`. The A of "Let A_h" looks upright on the page and is written italic like the rest. Look-alike pair: the α, β in "(3) under α or β" look like Greek α and β and are read so.
- **PDF 578, 583:** in "α₁, α₂", the representations are read as Greek α by shape (the open bowl with horns), following the conventions file.
- **PDF 584:** "c_13/c_23 = c_12/(+1)" is kept as printed.

## What looks wrong in the original (kept as printed, each with a comment in the file)

- PDF 562, fn 24: "1 am indebted", with the digit 1 for "I" (seen at 1000 dpi).
- PDF 563: "correspondig".
- PDF 564: "both manifolds way be"; "V_i^2" (no brackets) twice.
- PDF 565: "buth"; "simpexes" in the display.
- PDF 566: "Supose".
- PDF 567: "diplacement".
- PDF 568: "V_ij^2" (no brackets).
- PDF 569: "a boundary face F" where Γ is meant; "consides".
- PDF 570: "the the".
- PDF 571: "V_ij and V̄_kl^(2) have the (h+1) vertices", which mixes forms.
- PDF 572: the brace before Ȳ_i1 is missing; "Δ^12" without brackets.
- PDF 573: "a simplexes"; "M^(12" without its closing bracket.
- PDF 574: "{V_i^{l+1)}}", with the opening bracket missing; "und" twice; "X_i c_i".
- PDF 576: "V̄_ij and V̄_kh^(l+1)".
- PDF 577: "mentimed"; "represention".
- PDF 578: "in covered" for "is covered".
- PDF 579: "Ū_ij^k" without brackets; "₁V^(2)" without the subscript i.
- PDF 580: "proceed as in § 1", where the construction meant is probably that of § 9. It is linked to § 1 as printed.
- PDF 581: "und".
- PDF 582: "havind".

## Faint marks (sensible reading kept, no question for a person)

- PDF 561, fn 18: "p. 10:", with a broken last digit, read as "101".
- PDF 566: brackets of V_ij^(2) and V_l^(2) partly broken.
- PDF 567: "X_ic" is preceded by four dots and no comma.
- PDF 574: "J_{l+1,1}" has a broken digit.
- PDF 575: a brace printed like a parenthesis.
- PDF 581: ",." after "exists".

## Cross-references outside this entry

- All are outside the book: Brouwer's papers in Math. Ann. 71 and 79, Urysohn, Tychonoff, Hausdorff, Weyl, Radó, Kerékjártó, Veblen, and Wilson's Amsterdam Proceedings note. No `XREF` comments were needed.
- hopf-1928 already links to this entry (`wilson-1928`).

## Not done

- No HTML or PDF build, as the job instructs.
