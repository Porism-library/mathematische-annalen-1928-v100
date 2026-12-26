# Notes: hartogs-1928

F. Hartogs und A. Rosenthal, *Über Folgen analytischer Funktionen*, printed pp. 212–263,
PDF 218–269, in `source/entries/hartogs-1928.ptx`.

## What was done

- Read every page image (PDF 218–269) beside `./scan pagetext`, zoomed every display, every
  footnote block and every place with Fraktur letters, subscripts or overbars.
- Prose from the OCR, corrected against the page (the OCR garbles every Fraktur letter, most
  subscripts and the footnote marks; text words were mostly right).
- Mathematics from the zooms. Page comments `<!-- page N (PDF M) -->` at every page start.
- The figure (Figur 𝔉₁, PDF 230) was cropped: `assets/hartogs-1928-figure-1.pdf/.svg`.
- `./scan validate`: clean; every reference has its target.
- Manifest in `manifest.md`.

## Structure

- Introduction (unheaded) → `introduction`. Kapitel I–III → `section`; §§ 1–11 →
  `subsection`. Footnotes numbered 1–99 through the article plus 8a, 46a, 84a, 88a.
- Hilfssatz I, II → `lemma` titled "I", "II"; the three unnumbered Hilfssätze (§§ 7, 8, 9)
  → untitled `lemma`. Zusatz → `corollary`; Bemerkung (PDF 228) → `remark`.
- Every unheaded italic statement ("es gilt der folgende Satz:", the Cantor-Bendixson
  analogue, the statements of § 10, etc.) → `theorem` (or `corollary` for "Daraus folgt:"),
  per the standing rule; PreTeXt adds a heading the original lacks.
- The two "Bemerkung 1." / "Bemerkung 2." inside the long proof of the 2. Teilsatz of § 8
  (PDF 255–256) are kept as paragraphs with an `em` run-in head inside the proof (a remark
  block cannot sit inside a proof); ids hartogs-1928-teilsatz-bemerkung-1, -2.
- In § 5 the "Nachweis für den ersten Teil der Behauptung" is a `proof` with that title; the
  "Beweis für die Umkehrung" begins mid-sentence ("Der Beweis für die Umkehrung stimmt …"),
  so it is plain paragraphs with the spaced words as `em` (PDF 236).

## Renumbered divisions

| printed | PreTeXt number | xml:id |
|---|---|---|
| Kapitel I | 1 | hartogs-1928-kap-1 |
| Kapitel II | 2 | hartogs-1928-kap-2 |
| Kapitel III | 3 | hartogs-1928-kap-3 |
| § 1 | 1.1 | hartogs-1928-sec-1 |
| § 2 | 1.2 | hartogs-1928-sec-2 |
| § 3 | 2.1 | hartogs-1928-sec-3 |
| § 4 | 2.2 | hartogs-1928-sec-4 |
| § 5 | 2.3 | hartogs-1928-sec-5 |
| § 6 | 2.4 | hartogs-1928-sec-6 |
| § 7 | 3.1 | hartogs-1928-sec-7 |
| § 8 | 3.2 | hartogs-1928-sec-8 |
| § 9 | 3.3 | hartogs-1928-sec-9 |
| § 10 | 3.4 | hartogs-1928-sec-10 |
| § 11 | 3.5 | hartogs-1928-sec-11 |

Every reference to them in the entry is an `xref text="custom"` with the printed label
("§ 10", "Kap. I", "§§ 8–9" as two xrefs). No other entry refers to this one as far as seen.

## Page references

All "S. 219", "S. 221–222", "S. 224–225", … are `xref text="custom"` to the paragraph, block
or footnote meant, with ids added (p-streifen-t, p-runge-approx, p-vorgeschrieben,
p-streifen-221, p-b-enthaelt-a, p-beispiel-planeten, p-beweis-alpha, p-beweis-beta,
p-drittens, p-ablenkung, p-h-gebiet, p-flaschenhals, p-fall-5c, …). Judgments a reviewer may
check:
- fn 15 "S. 221–222" → the Bedingung-B theorem; "S. 223" → the paragraph where B ⊃ A is shown.
- p. 222 "Rungeschen Satzes (S. 219)" → the paragraph on PDF 225 citing Runge's simultaneous
  approximation theorem.
- fn 32 "im Gegensatz zu S. 228" → the paragraph on PDF 234 about altering the strips.
- p. 253 "S. 248, Z. 8 v. u. bis Z. 5 v. u." → case 5c) paragraph; "S. 250, Z. 9" → the
  Bemerkung 2 paragraph (PDF 256).
- p. 260 "den Satz von S. 236" → the theorem "Γ₀ kann nur dann eine β-Menge sein …".
- fn 88a "dem Satze auf S. 255" → satz-10-3.

## Footnote marks printed again

The original repeats a footnote mark where an earlier note applies again (9 on PDF 223;
30 on PDF 235; 31 on PDF 236; 19, 20 on PDF 237; 52, 53 on PDF 247; 62 on PDF 257; 69 on
PDF 253, 254; 79 twice on PDF 258; 80 on PDF 257; 97 on PDF 269). Each repeated mark is
recorded in a comment, not printed. The footnote-continuation lines "(Fortsetzung der
Fußnote N) auf nächster Seite.)" are printer's lines and are omitted (comment at each).

## Readings a reviewer should check

- PDF 229, fn 21: subscript of ζ read as i (its dot not visible), as ζ_i on PDF 230; the
  second subscript of 𝔣_{να}, ζ_{να}, 𝔣*_{να} read as α (tiny; could be italic a).
- PDF 233: 𝔊_α, Ḡ_α subscript read as α (as 𝔊_α on PDF 229 and 𝔉_α on PDF 243).
- PDF 236 fn 32: the polygons are printed with italic f (f_{να}, f*_{νμ}), where the text
  (PDF 237) uses Fraktur 𝔥 for the analogous polygons — kept as printed.
- PDF 253–255: the strip heads 𝔎₂**, 𝔎₂*, 𝔎ₙ**, 𝔎ₙ* read as Fraktur K (their top differs
  from the 𝔑 = R of the rectangles 𝔑₁, 𝔑₂); worth a check at higher resolution.
- PDF 241–242: the union M and the sets B_ν of Satz 2 (§ 6) are upright sans-serif, written
  `\mathsf{M}`, `\mathsf{B}`, unlike the italic M of Satz 1.
- PDF 248: "trotzdem Γ̄ … deshalb Γ nicht H-reduzibel" — the second Γ shows no bar.
- PDF 262: in the Bedingung-A statement "relativ zu Γ (bzw. zu ℭ)" the first Γ shows no bar,
  the next "von Γ̄" has one; kept as seen.
- Dotted plus ∔ (union) read as `\dotplus` wherever the dot is visible; plain + kept where
  none is visible (e.g. M = [M − (𝔊·M)] + Σ(𝔓_ν·M), PDF 265; N* = N + Σ𝔤_ν, PDF 267;
  … + B_ν, PDF 256).
- PDF 246: old not-equal sign (= with vertical stroke) written `\neq`.

## What looks wrong in the original (kept as printed)

- PDF 227: "|f_{ν_n}(z)| > ½" — the point is z_n but the page prints "(z)".
- PDF 244 fn 54: "daselbe" for "dasselbe".
- PDF 254: "povisorischen" for "provisorischen".
- PDF 262 fn 85: "Inernn" for "Innern".
- PDF 239: "JordanscheKurve" printed without a space (written with a space; comment).
- Broken letters, read at their sense with comments: "Rolle" (PDF 219), "in" (PDF 232
  fn 25), "ja" (PDF 252), "Nachbarabschnitten" (PDF 255), "nicht" (PDF 261).

## Typographic differences

- Spaced (gesperrt) and italic words → `em`; italic theorem statements → PreTeXt's own style
  (no `em`); where a statement mixes italic and upright parts ("oder auch", PDF 256, 258,
  259, 263), PreTeXt sets it all in its theorem style (comments mark the upright parts).
- The small-type paragraph of examples (PDF 245–246) is set at normal size (comment).
- Footnote 14's mark stands after "d_n" inside a quoted formulation (PDF 224); PreTeXt allows
  no footnote in `q`, so it is moved to the end of the quotation (comment).
- The figure stands beside the text on PDF 230; it follows the paragraph here.
- The definition of Bedingung A (PDF 223) is a paragraph, not a block.

## Conventions to add

- Dotted plus ∔ (Vereinigung) → `\dotplus`; a plain + where no dot is printed.
- Upright sans-serif set letters (Hartogs–Rosenthal Satz 2, § 6) → `\mathsf{M}`, `\mathsf{B}`.
- Old not-equal (= with a vertical stroke) → `\neq`.
- Repeated footnote marks pointing back to an earlier note: comment only, no printed mark.
- Printer's continuation lines of footnotes ("Fortsetzung der Fußnote … auf nächster
  Seite") omitted with a comment.

## Not done

HTML/PDF builds and the comparison are left to the worker and reviewer, as instructed.
