# Manifest: bohr-1928

Harald Bohr, „Über die Verallgemeinerungen fastperiodischer Funktionen“,
Math. Ann. 100, printed pp. 357–366 = PDF 363–372 (offset +6). German.

## 1. Front matter

- Title (PDF 363): "Über die Verallgemeinerungen fastperiodischer Funktionen." (final period dropped).
- Byline: "Von Harald Bohr in Kopenhagen." → `<author>Harald Bohr</author>`, the full byline in a comment.
- No abstract, date line at the end: "(Eingegangen am 7. 7. 1928.)" (PDF 372).
- One footnote (PDF 363, mark after "angegeben").

## 2. Divisions

- Unnumbered opening (PDF 363–364) → `introduction`.
- Articles numbered "1." to "7." with no titles → `section` with `<title/>`:
  `bohr-1928-sec-1` (PDF 364) … `bohr-1928-sec-7` (PDF 371).
  PreTeXt numbers them 1–7, as printed.

## 3. Numbered items

| printed | page | what | id | markup |
|---|---|---|---|---|
| (1) | 358 (PDF 364) | boxed F = H(E) | bohr-1928-eq-1 | `number="yes"` |
| (1) | 362 (PDF 368) | H(E) = F, same equation again | bohr-1928-eq-1-again | `\tag{1}` |
| (2) | 363 (PDF 369) | H_W(E) = F_W | bohr-1928-eq-2 | `number="yes"` |
| (3) | 365 (PDF 371) | Schmidt's inequality | bohr-1928-eq-3 | `number="yes"` |

Unnumbered displays: PDF 364: 2; 365: 0; 366: 4; 367: 6; 368: 3 (+1 numbered); 369: 1 (+1);
370: 4; 371: 0 (+1); 372: 0; 363: 0. Total 20 unnumbered + 4 numbered = 24.
References: (1) many times, (2) once, (3) once — all `xref`.

## 4. Numbering

Journal volume, `porism.numbering="article"`: sections 1–7, equations 1, 2, 3 in the run;
the repeated (1) hand-tagged.

## 5. Macros and notation

- Bold italic capitals for sets of functions: **E**, **F**, **H**, **Φ** → `\boldsymbol{...}`.
- H_S, H_B, H_W, H_G, F_W plain italic (lighter than the bold H, F beside them).
- D, D_S, D_B, D_W plain italic.
- "Ob. Gr." (obere Grenze) with limits beneath → new macro `\ObGr` = `\mathop{\mathrm{Ob.\,Gr.}}\limits`.
- ⊂ (PDF 368), Λ (sloped capital, written `\Lambda` per conventions), ε as `\varepsilon`, τ, ξ, ν.
- `\boxed{}` for the two framed displays (PDF 364, 368).

## 6. Bibliography

None; citations in the prose (journal names → `pubtitle`, Weyl's title → `articletitle`).

## 7. Figures

None.

## 8. Render risks

`\boldsymbol{\Phi}` (bold Greek capital): `\boldsymbol`, not `\mathbf`.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

- PDF 363: "(Math Ann. Bd. 97)" — no period after "Math".
- PDF 366: "mehrererer" for "mehrerer".
- PDF 371: "Lassen wir ε gegen Null stehen" (for "streben").
- PDF 368: "die engste aller Hüllen H(E)" — H plain, not bold, and without subscript.
- PDF 370: "ε₁ > ε₂ … > εₙ …" printed with a missing ">" between ε₂ and the dots.
- Spellings vary: "Besicovitsch" (PDF 363 ×2, 364, 365 first) then "Besicovitch".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
