# Notes: hopf-1928

Heinz Hopf, "Zur Topologie der Abbildungen von Mannigfaltigkeiten. Erster Teil. Neue
Darstellung der Theorie des Abbildungsgrades für topologische Mannigfaltigkeiten",
printed pp. 579–608, PDF 585–614. File: `source/entries/hopf-1928.ptx`.

## What was done

- Pass 1: OCR text of PDF 585–614 read whole; structure, numbered items and footnotes listed
  in `manifest.md`.
- Pass 2: every page looked at once, then read in zooms (about 4 per page, 600 dpi for the
  doubtful glyphs). Prose from the OCR checked against the zooms; all mathematics from the
  zooms. The entry runs from the heading on PDF 585 to "(Eingegangen am 4. 8. 1927.)" on
  PDF 614; the next entry (kneser-1928) starts on a new page, PDF 615.
- Pass 3: `./scan validate` clean; every reference has its target.

Structure: an unnumbered `introduction`, then sections § 1–§ 5 (numbered 1–5 by PreTeXt,
the printed numbers, so **no renumbered divisions**). Footnote 6 is printed on the heading of
§ 1 and hangs on its first word; footnote 15 is printed on the word "Beweis" of the proof of
Hilfssatz I and hangs on its first word (comments in the file). Page comments for every
printed page 579–608.

Counts: 47 theorem-like blocks (Satz → `theorem`, 16 in § 1, 5 in § 4, 9 in § 5, plus one
untitled italic statement in § 3; Hilfssatz → `lemma`, 8; Zusatz → `corollary`, 6;
italic definitions without heading → `definition`, 2), 20 footnotes, 26 `md` displays (PDF 588: 1, 589: 1, 590: 6, 591: 1, 595: 1, 596: 1,
608: 8, 609: 2, 610: 2, 611: 1, 612: 1, 613: 1)
(9 of them with hand labels: § 4 (1)–(7), § 5 (1), (2)). Display count checked page by page
against the scan.

## Numbering and identifiers

- Journal volume: each Satz/Hilfssatz/Zusatz has its printed numeral as `title` (IIa\*,
  IIIb\* with the star). The Satz numbering restarts in §§ 1, 4, 5, so the ids carry the
  section: `hopf-1928-s1-satz-IIa`, `hopf-1928-s4-satz-III`, `hopf-1928-s5-satz-IV`;
  Hilfssätze `hopf-1928-hilfssatz-IIIb-star`; Zusätze `hopf-1928-hilfssatz-IIa-zusatz-2`.
- Display numbers restart in § 5, so every label is a hand `\tag{}`; ids
  `hopf-1928-s4-eq-N`, `hopf-1928-s5-eq-N`; references are `xref text="custom"`.
- "Satz IV" is printed twice in § 5 (PDF 613 and PDF 614); both kept as IV, the second with
  id `hopf-1928-s5-satz-IV-2` and a comment.

## References

- Footnote cross-references "¹)b)", "²)", "¹²)" are `xref`s to the footnote with the printed
  number as text ("1) b)"). The mark "⁴)" printed a second time on PDF 596 (no new note) is an
  `xref` to footnote 4, with a comment.
- Wilson, Math. Annalen 100, S. 552 (fn. 5): `xref` to `wilson-1928`.
- Fn. 13 "Siehe ¹²), § 5" points into Hopf, Math. Ann. 96 (1926): `<!-- XREF: ... not in this
  book -->`.
- In § 2 and § 4 the author writes "Satz IIa", "Satz IIa\*" for Hilfssatz IIa, IIa\*: kept as
  printed, linked to the Hilfssatz.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 591: "der Punkte x_i^n" (superscript n), the points having been named x_1, x_2.
- PDF 592: subscript "g(x)" with a small g in u_{g(x)}(G(s^{n-1})).
- PDF 595: "Grad γ_{F(x)}(𝔉(E^n))" with a Fraktur 𝔉 where the map F is meant.
- PDF 600: Hilfssatz IIa\*: "von Q_0 und k^{n-1} − M_0" (M_0, and k without subscript 0).
- PDF 601: "Gebietsvarianz" for Gebietsinvarianz.
- PDF 602: "dargestelltt".
- PDF 604: "die Abbildungen g_t" where the family is a_t.
- PDF 609: "∑_{j=1}^{i+1} k_j" without the superscript n−1.
- PDF 612: "der absolute Betrag der Grades".
- PDF 614: "Satz IV" a second time.

## Faint or broken marks (sensible reading, comment in the file)

- PDF 591 "Prcduktregel" (o printed open) → Produktregel.
- PDF 593 "Bea..kungen" (letters damaged) → Bedeckungen.
- PDF 594 "eir.eindeutigen" → eineindeutigen.
- PDF 597 "F von k'": the superscript l of k^l is printed as a short stroke like a prime → k^l.
- PDF 599 a stray stroke after "auf".
- PDF 607: in ϱ(f_{i/c}(x), f_{(i+1)/c}(x)) the denominators c are barely printed (the
  fraction bars are clear; the next line prints the same fractions in full) → written with c.
- PDF 612 "= υ" (0 open at the top) → 0.
- PDF 614 "sicn" → sich.

## Judgments for the reviewer

1. **PDF 608, display (1)**: 0 < Δ < (1/8) ϱ(ξ, μ^n − φ_ξ). The small digit reads as 8 at
   600 dpi; the old-style 3 of this type ("3Δ" a few lines lower) has an open left side,
   which this digit does not seem to have. Please confirm 8 against 3.
2. **"Ordnung" u_ξ** (PDF 588 onwards): the letter has no descender, so italic u, not μ.
3. **𝔵 (Fraktur x)** for the point of the third space ℜ^n (PDF 589–591, 612–613): the glyph
   has a hooked descender (Fraktur r has none).
4. **a / α as subscripts**: on PDF 605–606 and 610 the counts are a (E_1, …, E_a; x_1, …,
   x_a) and the running index α (E_α, x_α, ∑_{α=1}^{a}); on PDF 610 the two glyphs are
   distinguishable. On PDF 600 (proof of Hilfssatz IIIb: "Punkte x_a", "k_a^{n+1}",
   "k_{a,i}^{n+1}") the subscripts look like a at 600 dpi and are written a; α is possible.
5. **PDF 600**: "k_1^{n+1}, k_2^{n+1}, …, k_l^{n+1}" — the last subscript read as l.
6. **PDF 607, footnote 19**: "h_i^* spielt hier die Rolle von h_i in III" — the second
   subscript's dot is not visible; it could be t.
7. **Untitled italic statements as blocks**: PDF 602 (covering by elements) → `theorem`;
   PDF 603 ("Wir nennen nun die Mannigfaltigkeit M^n orientiert …") and PDF 604
   ("a heißt kompakt in dem Punkte ξ …", printed inside a paragraph) → `definition`.
   Italic phrases inside prose that are not statements (PDF 604 "für alle Punkte", PDF 613
   "daß die Abbildungen … kompakt sind") are `em`.
8. Zusätze to Hilfssätze → `corollary` (title 1, 2 where numbered). The Zusatz to
   Hilfssatz I and Zusatz 2 to IIa include their one-sentence justification, as printed in
   the same paragraph.
9. The enumerated definitions halbglatt/fastglatt/glatt (PDF 605) are an `ol` (marker "1.").
10. The letter-spaced "Die Beweise von IIa\* und IIIb\*" (PDF 601) is `em`; the lone "Beweis."
    heads are `proof`. The "Beweis." of equation (2) in § 5 (PDF 611) is a standalone `proof`.
11. Footnote 1's items a), b), c) are separate paragraphs in print; a footnote holds no
    paragraph, so they run on (comment in the file).
12. Fn. 4 "„Klasseninvarianten von Abbildungen“" (title of the second part) is an
    `articletitle` with its quotation marks inside as `q`.

## Conventions to add

- **⊄ "nicht enthalten in"** (⊂ with a vertical stroke; Hopf defines it in fn. 7):
  `\not\subset`. **⊂ used for "is a point of"** (x ⊂ M^n) kept as `\subset`.
- **≠ printed as = with a vertical stroke**: `\neq`; **≡ with a vertical stroke**:
  `\not\equiv` (PDF 592).
- **Upright sans-serif capitals**: Hopf's second space 𝖯^n (PDF 588 on) → `\mathsf{P}`, as
  for Jarník's P; one paragraph of PDF 612 has an upright sans-serif 𝖤^n beside italic
  elements → `\mathsf{E}`.
- **Fraktur R as a space or as the boundary operator** (ℜ^n, ℜ k^l): `\mathfrak{R}`, not
  `\Re` (which the conventions keep for the real part).
- **κ**: `\kappa` (G_κ PDF 593, e_κ PDF 595, κ = ∑ … PDF 613).
- **Satz numbering that restarts per §** in a journal article: numeral as title, section in
  the id.

## Renumbered divisions

None.
