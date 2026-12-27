# Notes: rado-1928

Tibor Radó, *Über das Flächenmaß rektifizierbarer Flächen*, printed pages 445–479, PDF 451–485.

## What was done

- Pass 1: I read the OCR of all 35 pages and recorded the structure in `manifest.md`.
- Pass 2: I checked every page against 300-dpi zooms of the whole text block, in two or three slices per page. Prose comes from the OCR, corrected against the zooms; every formula was read from the zooms, and the doubtful glyphs again at 600 dpi. The whole entry is in `source/entries/rado-1928.ptx`, from the title to "(Eingegangen am 22. 11. 1927.)". The next entry (van-der-corput-1928) begins on PDF 486.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts from the source: 51 displays with `number="yes"` ((1)–(51)), plus the hand label (7*) and a second printing of (4). There are 40 footnotes (1–39 and 36a), 35 page comments (pages 445–479), 15 theorems and 1 corollary. There are no figures.

## Renumbered divisions

None. The two Teile are sections 1 and 2 and the §§ are subsections; § numbers restart in each Teil, as printed. The articles (Nr.) are untitled subsubsections, so PreTeXt's numbers match the article's citations "I, 2, 4", "II, 1, 7". One exception: **§ 2 of Teil I opens without a printed "1."** (PDF 460), but its next article is "2.". I set the opening as article 1 (`rado-1928-teil-1-sec-2-nr-1`) so that the later numbers stay as printed. PreTeXt therefore shows a number 1.2.1 that the page does not print. Reviewer: please check this choice.

## Conventions to add

- **≠ in the old form** (= with a vertical stroke, which OCR reads as "+0"): `\neq` (PDF 466 onward).
- **⊂ used for membership** ("(u, v) ⊂ B", "P ⊂ 𝔎(F; ε)"): kept as `\subset`, as printed.
- **Underlined lim** (lower limit): `\varliminf`, which other entries already use.
- **Ditto marks** inside a display ((26), PDF 470): written `\text{''}`, three times.
- **Fraktur set letters**: 𝔓 projection, 𝔎 kernel, 𝔇, ℭ, 𝔐 → `\mathfrak{P}`, `\mathfrak{K}`, `\mathfrak{D}`, `\mathfrak{C}`, `\mathfrak{M}`.

## What looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 465, end of I, 2, 7: "in der Projektion Γ von Γ auf ε" has no subscript ε on the first Γ, though Γ_ε is used for this projection elsewhere. A space is left after the Γ.
- PDF 469, footnote 25: "4(ac − bd)²" and "Δ = ac − bd ≠ 0". The text defines Δ = ad − bc (PDF 468).
- PDF 471, (36): "V_B(f(ζ) − τ*) ≠ 0", whereas the neighbouring formulas (38), (39) and the Rouché display have V_Q.
- PDF 475, proof of II, 1, 4: "(ū, v̄) = B̄_k", with = where the line above has ⊂. The same line prints "1, 2, ....ν", with a fourth dot where the comma would be (written `1, 2, \ldots, \nu`).
- PDF 482, II, 2, 5 c): the list "Π_n, F_n^(1), F_n^(2), …, F_n^(k)" ends with (k), while the following display ends with (ν).
- PDF 484, proof of II, 3, 3: "Ableitungsformel in II, 2, 1". The derivative formula is the Satz of I, 3, 1; II, 2, 1 is the definition of polyhedral surfaces. **I left this reference without a link and put a comment there.** Linking it to I, 3, 1 would correct the author, and linking it to II, 2, 1 would mislead the reader. Reviewer: please decide.
- PDF 479, footnote 34: the parenthesis opened before "La semi-continuité" is never closed; the note ends "3 (1924)."

## Faint or broken marks, kept at their sensible reading (comment in the source)

- PDF 453: "erfüllt ist. so" — read as a worn comma.
- PDF 455, fn 10: the last letter of "értesitő" is damaged.
- PDF 456: a raised dot after "Maßes" (speck).
- PDF 457, fn 14: the 9 of "(1925)" is broken.
- PDF 465: the superscript of the first case of x_n(u, v) is worn. Its shape is a 1, unlike the 2 below it, so I read x_n^(1).
- PDF 469, fn 25: "ist" is damaged.
- PDF 475: the first relation sign of the chain "lim G_n ≧ …" is damaged; read as ≧.
- PDF 476: "als Funktion der Fläche F'" — the raised mark is read as a misplaced comma.

## Judgments for the reviewer

- **Theorem blocks.** These statements have no printed heading: a numbered article (in roman or italic type) or an "a)"/"b)" item, followed by "Beweis." or by its argument. Following the standing rule, I marked them as `theorem`. A `proof` element is used only where "Beweis." is printed; elsewhere the argument is plain paragraphs. Each block has a comment. The italic summary sentences of II, 1, 6, II, 1, 8 and II, 3, 4 stay `<em>` inside their paragraphs, because they state consequences without proofs.
- **"Korrollar."** (PDF 480, spelled so, letter-spaced) is a `corollary`, so PreTeXt prints its own heading and the double-r spelling is lost. The comment records it. The later citation "nach dem Korrollar zu II, 2, 3" (PDF 483) keeps the printed words as link text.
- **Footnote 1** hangs on the title; it is attached to the first word of the Einleitung.
- **Footnote 19** is marked inside the display of PDF 461; it is placed right after the display.
- **Einleitung**: `introduction` cannot have a title, so the heading is recorded in a comment, as in alexits-1928 and csillag-1928.
- **(43)/(44)** (PDF 475): one brace after "F:" spans both numbered lines in the original. The brace is dropped, and the two lines are aligned, each with its own number.
- **Repeated (4)** (PDF 482): the display is printed again with its label; it is written with `\tag{4}`.
- **v / ν**: the summation index and the count of the regions B_1, …, B_ν (pointed at the bottom) are ν; the parameter coordinate is v. Settled on zooms (e.g. PDF 454, 473).
- **ε**: every "Ebene ε" is a Greek epsilon (PDF 454, 460 zooms), never e.
- **Ditto marks** in (26): written as `\text{''}`.

## Effort

The work was done in one session, page by page: about 70 zooms, with validation at three points.
