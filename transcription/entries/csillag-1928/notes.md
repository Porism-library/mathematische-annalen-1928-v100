# Notes: csillag-1928

Paul Csillag, *Untersuchungen über die Borelschen Verallgemeinerungen des Picardschen Satzes*,
printed pages 367–383, PDF 373–389. The whole article is in one file,
`source/entries/csillag-1928.ptx`, from the title on PDF 373 to "(Eingegangen am 18. 10. 1927.)"
on PDF 389 (the next entry, mahler-1928, begins on PDF 390).

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page; every formula read from zooms
  (300–600 dpi, in `zoom/`). Page comments `<!-- page N (PDF M) -->` at every printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 1, 5, 5, 5, 7, 13, 9, 5, 9, 7, 6, 4, 8, 6, 6, 9, 3
  for PDF 373–389. The file has the same counts.

## Structure and markup choices

- "Einleitung." is an `introduction` with no title, as in alexits-1928, because the schema allows no title there.
- Sections 1–8 are `section`s whose PreTeXt numbers 1–8 match the printed ones. **Renumbered divisions:** none.
- Satz I–IX and I* are `theorem` with the numeral as `title` (`I*` for Satz I*). The Hilfssatz of §3
  is an untitled `lemma`, so PreTeXt prints a number for it that the original does not have. The
  Hilfssätze A, B (§7) and A, B, C (§8) are `lemma`s titled with their letters. Picard's theorem
  (PDF 383) is printed in italics with no heading, so it is an untitled `theorem`.
- Satz VII: "(Von Pólya-Saxer.)" is a `creator`. The page prints footnote mark 8) both on PDF 383
  ("Satzes von Pólya-Saxer⁸)") and after this heading on PDF 384. There is only one footnote (on
  PDF 383), so it is attached to the first mark and the second is recorded in a comment.
- Text headed "Beweis." is a `proof` (property d), the Hilfssatz, Satz II, III, IV and VII). Text
  that proves something without that heading is plain paragraphs (Satz I, V, VI, VIII, Picard).
- The properties a)–k) of §1 and §7 are paragraphs that begin with their printed labels. References
  such as "Eigenschaft g)" are plain text.
- Equation labels are (S.N), so every one is written by hand with `\tag{S.N}`, with ids
  `csillag-1928-eq-S-N`. References to them are `xref text="custom"`. (1.2.) is printed with a
  final period and tagged that way; it is cited in the text as "(1.2)". In a display of several
  lines, the tag is on the last `mrow`. No (4.6) is printed: the display between (4.5) and (4.7)
  has no label.
- References written without parentheses, "Aus 3.9" (PDF 379) and "von 4.2" (PDF 380), keep that
  form as the link text.
- References to sections, written "(3.)", "nach 1. und 2.", "§ 2" (fn. 2) and "in 4." (fn. 9), are `xref`s to the sections, with the printed text.
- Byline: "Von Paul Csillag in Budapest." becomes `<author>Paul Csillag</author>`.

## Readings a reviewer should check

- **i or l in second-order subscripts** (PDF 377, 380, 385). In this type a subscript i on an
  exponent looks like l. In (4.2) the context forces i, though it looks like l. I read i in the
  exponents of (2.6) and (7.2), A₀e^{g_i} = A_i, and in g_{i,1}, g_{i,2} in (7.3) and (7.4). I read l
  where the index of a sum or determinant is l: (2.5), the determinant A₀ and the Wronskian, PDF 377–378.
- **z₁ for z** (PDF 377–379). The page prints e^{g_n(z₁)} in (2.4), "a_l^{(i)}(z₁)" on PDF 377,
  f₁(z₁) in (3.1), (3.5) and in (3.9) and the line before it. These are kept as printed, with comments.
- **z_i^* = (ϱ+ε)²/z̄_i** (PDF 378). The bar over z is printed as two dots. I read the subscript of
  the denominator as i.
- **"[g_i(z) − g_l(z)]⁺_{(z)=ϱ}"** (Satz IV, PDF 382): kept as printed, with parentheses where the
  text elsewhere has |z|.
- **"f₁(z), f₂(z)"** in property k) (PDF 384): a comma is printed, though the inequalities that follow are about the product. Kept as printed.
- **Satz VI** (PDF 383): "alle Derivierten von f(z) … fⁿ(z)". The first f is damaged and shows no
  prime. I read f(z), but f′(z) is possible.
- **Not-equal sign** (PDF 384, 388, 389): it is printed like a plus sign (probably the old =|=
  sign, worn). It is set as `\neq`, as ackermann-1928 and gruss-1928 do.
- **Satz VIII** (PDF 388): the first coefficient of the identity is broken (only a fragment shows).
  a₁ is supplied, with an `UNREADABLE` comment.
- **PDF 388, top**: "lim" is printed without the bar used in Hilfssatz B, and its exponent is faint.
  I read it as Ω.
- ϰ (PDF 376) is written `\kappa`.

## Looks wrong in the original (kept as printed)

- "nächst genügend schnell" (PDF 387), presumably for "wächst". Read on a 600 dpi zoom.
- "Hifssatz B" (PDF 388).
- "daß 1 = 0.," (PDF 383): a period and a comma.
- "(δ = 1, 2, …, n)" after the first display on PDF 389, with δ where the index is i.
- "nach Satz I und VI" (PDF 383), inside the proof of Satz VI. Satz V may be meant. Linked as printed.
- "folgt die Formeln (2.6), (3.5), (4.1) in Betracht gezogen" (PDF 380): grammar as printed.
- "\overline{n−1}" (PDF 382): an overline is printed over n − 1. Kept.
- "g^*(ϱ) = Σ g_{i,1}(ϱ)" (PDF 386): no "+" on g_{i,1}, unlike the line above. Kept.
- "ϱ > ½ ε ≦ ϱ" (PDF 387): no comma between the two conditions.
- The (3.11) bound has exponent "2 ϱ/ε", while (3.5) has 2ϱ/ε as one fraction. Each is kept as printed.

## Damaged letters read at their sensible reading (comments in the file)

"Herren" with a raised e (PDF 374). "Spezialfall" (PDF 381). "sind", whose s looks like e (PDF 382).
"Satz I" with a damaged numeral (PDF 382). "Funktion f(z)", where the n looks like r and the f is broken (PDF 384).
"Funktionen" (PDF 384). "bewiesenen" (PDF 386). "der" (PDF 388). "Satz VIII", with a damaged S (PDF 388).
g(ϱ) in Satz IX (PDF 389). The broken plus in "ϱ + ε < r" (PDF 378). Footnote 7 (PDF 380) is printed without its number.

## Conventions to add

- ϱ (the period's rho) → `\varrho`; φ → `\varphi`.
- Upper limit printed as "lim" with a bar → `\mathop{\overline{\lim}}\limits_{...}`. lim inf →
  `\liminf`.
- "Max" as an operator → `\operatorname{Max}` (subscript on the bar, |…|_{|z|=ϱ}), or
  `\operatorname*{Max}` where the page sets the subscript under Max. No macro was added to main.ptx.
- An equation label printed (S.N) in an article: `\tag{S.N}` by hand. Where a display of several
  lines carries one label, it goes on the last `mrow`.

## Not settled

Nothing unreadable remains, apart from the supplied a₁ in Satz VIII (PDF 388).
