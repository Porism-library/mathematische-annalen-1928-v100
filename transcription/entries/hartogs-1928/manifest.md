# Manifest: hartogs-1928

F. Hartogs und A. Rosenthal, *Über Folgen analytischer Funktionen*, Math. Annalen 100,
printed pp. 212–263, PDF 218–269. Root element `chapter`, id `hartogs-1928`.

## 1. Front matter

- Title as printed: "Über Folgen analytischer Funktionen." (final period dropped).
- Byline: "Von F. Hartogs in München und A. Rosenthal in Heidelberg." → two `author`
  elements, byline kept in a comment.
- No abstract, keywords, date line except the closing "(Eingegangen am 15. 12. 1927.)"
  (PDF 269), kept as the last paragraph.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (unheaded introduction) | `introduction` | — | 218–219 |
| Kapitel I. Verteilung der Stellen gleichmäßiger und ungleichmäßiger Konvergenz | section 1 | hartogs-1928-kap-1 | 219 |
| § 1. Einfachste notwendige Bedingungen. Hilfssätze | subsection 1.1 | hartogs-1928-sec-1 | 219 |
| § 2. Notwendige und hinreichende Bedingung | subsection 1.2 | hartogs-1928-sec-2 | 223 |
| Kapitel II. Grenzfunktion vorgeschrieben | section 2 | hartogs-1928-kap-2 | 226 |
| § 3. Aufstellung einer hinreichenden Bedingung | subsection 2.1 | hartogs-1928-sec-3 | 226 |
| § 4. Notwendige und hinreichende Bedingung | subsection 2.2 | hartogs-1928-sec-4 | 231 |
| § 5. Charakteristische Eigenschaften der Grenzfunktion | subsection 2.3 | hartogs-1928-sec-5 | 235 |
| § 6. Eigenschaften der Grenzfunktion auf Γ₀ | subsection 2.4 | hartogs-1928-sec-6 | 237 |
| Kapitel III. Geometrische Umformung der Bedingungen A und B | section 3 | hartogs-1928-kap-3 | 244 |
| § 7. Die Hauptpunkte | subsection 3.1 | hartogs-1928-sec-7 | 244 |
| § 8. Umformung der Bedingung B | subsection 3.2 | hartogs-1928-sec-8 | 247 |
| § 9. Umformung der Bedingung A | subsection 3.3 | hartogs-1928-sec-9 | 257 |
| § 10. Neue Umformung der Bedingungen A und B | subsection 3.4 | hartogs-1928-sec-10 | 259 |
| § 11. Verallgemeinerung auf beliebige abgeschlossene Mengen, die die Ebene nicht zerlegen | subsection 3.5 | hartogs-1928-sec-11 | 266 |

The §§ are numbered 1–11 through the article; PreTeXt numbers them within the chapters.
Every reference to a § or Kapitel is an `xref` with `text="custom"` and the printed label.

## 3. Numbered and unnumbered items

- Hilfssatz I, II (PDF 222): `lemma`, titles "I", "II" (hartogs-1928-hilfssatz-1, -2).
- Hilfsatz (§ 7, PDF 247), Hilfssatz (§ 8, PDF 249), Hilfssatz (§ 9, PDF 257): unnumbered
  `lemma` (hilfssatz-3, -4, -5).
- Zusatz (PDF 224, 232): `corollary` (zusatz-1, -2). Bemerkung (PDF 228): `remark`.
- "Bedingung A" (PDF 223): a paragraph with id hartogs-1928-bedingung-a; "Bedingung B"
  statement (PDF 227–228): `theorem` hartogs-1928-bedingung-b.
- Conditions I, II (PDF 232): `theorem` satz-4 with an `ol` (items bedingung-I, -II).
- Properties 1.–4. (PDF 236): `theorem` satz-5 with an `ol` (eigenschaft-1 … -4).
- Sätze 1, 2 of § 6 (PDF 239, 241): `theorem` titled "1", "2" (satz-6-1, satz-6-2).
- 1./2. Teilsatz of § 8 and § 9: `theorem` titled "1. Teilsatz", "2. Teilsatz".
- Unheaded italic statements: `theorem`/`corollary` blocks (rule 8), each with an
  Original comment.
- One numbered display: (1), PDF 240, hartogs-1928-eq-1, `number="yes"`.
- One figure: "Figur 𝔉₁", PDF 230, hartogs-1928-figur-1.
- Footnotes 1–99 numbered through the article, plus 8a, 46a, 84a, 88a.

## 4. Numbering

Journal volume, `porism.numbering="article"`. Only display (1) is numbered, the first in the
article's run.

## 5. Macros and notation

No new macros. Forms used: `\mathfrak{G}` (domains), `\mathfrak{S}` (strips), `\mathfrak{H}`,
`\mathfrak{F}`, `\mathfrak{C}`, `\mathfrak{R}`, `\mathfrak{T}`, `\mathfrak{K}`, `\mathfrak{Q}`,
`\mathfrak{P}`, `\mathfrak{B}`, `\mathfrak{E}`, `\mathfrak{D}` (Durchschnitt), `\mathfrak{U}`
(Umgebung), `\mathfrak{A}`; lower-case Fraktur `\mathfrak{g}, \mathfrak{f}, \mathfrak{h},
\mathfrak{k}, \mathfrak{p}, \mathfrak{s}, \mathfrak{r}`; `\Gamma`, `\overline{\Gamma}`;
`\dotplus` for the dotted plus (∔) of set union; `\mathsf{M}, \mathsf{B}` for the upright
sans-serif letters in Satz 2 of § 6; `\leqq, \geqq` per conventions; `\neq` for the old
not-equal sign.

## 6. Bibliography

None; references are in footnotes, `pubtitle`/`articletitle` per conventions.

## 7. Figures

Figur 𝔉₁ (PDF 230), cropped by `./scan crop 230 84 268 139 142 1`.

## 8. Render risks

`\dotplus`, `\mathsf`, lower-case `\mathfrak` — all standard in MathJax and amssymb.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.
