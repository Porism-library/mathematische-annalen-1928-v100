# Notes: van-der-waerden-1928 (Berichtigung), printed p. 752, PDF 758

## What was done
- Pass 1: looked at the whole page and wrote manifest.md. The entry is one paragraph under its title. The page has nothing else on it: no running head, no other entry.
- Pass 2: took the prose from `./scan pagetext 758` and checked it line by line against zooms (z1–z4 at 270 dpi). Read the relation signs on zooms at about 500 dpi (z5, z6). Joined the words split at line ends: Nach-dem, Unglei-chung, er-forderlich, Mannigfaltig-keit, Primär-komponenten, Be-hauptung.
- OCR errors corrected from the image (none of them are in the print): "Bözoutschen" → Bézoutschen, "8. 497" → S. 497, "Schlußparsgraphen" → Schlußparagraphen, "$ 12" → § 12, "Sehnittpunktes" → Schnittpunktes, "ais" → als, "Primidenle" → Primideale. The OCR also dropped "ren" from "gehö-ren", which the page prints whole.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts
- Displays: 0 on the page, 0 in the file. Footnotes: 0. Figures: 0. Numbered items: 0.

## Judgments to check
- **Title** (PDF 758): I kept the placeholder's title, which matches the page apart from the closing full stop (dropped, as for every title). The quoted title of the corrected paper is in `<q>`. I did not put `<articletitle>` or `<pubtitle>` inside the chapter title. The bold "99" is typography and is not marked.
- **Byline** (PDF 758): none is printed. `<author>B. L. van der Waerden</author>` comes from job.yml, and a comment in the file says so.
- **Relation signs** (PDF 758): read at about 500 dpi as χ ≧ m, χ ≦ m (the cited inequality, wrong by the author's own account; kept as printed) and Σχ ≧ Σm. They are written `\geqq` / `\leqq` as the conventions require. The equals signs in "χ = m", "Σχ = Σm" and "Summanden = 1" are plain =.
- **Letters** (PDF 758): 𝔭, 𝔭′ are Fraktur (`\mathfrak{p}`). "r" in "Fall r = 1", "r-dimensionalen", "(n − r)" and "l_r" is italic r. n, m, M, M′ and Y are italic. The dense, heavy print makes every letter look bold; I took this as the scan, not a bold face.
- **The "Behauptung"** (PDF 758): it is set inside the paragraph in the same type, with no heading, so it stays prose and is not marked up as a theorem block.

## References outside the book
- § 12 (twice), § 10, § 6 and Satz 27, 3 all point into van der Waerden's paper in Math. Ann. 99, pp. 497–541. That paper is not in this book. Each has an `<!-- XREF: ... not in this book -->` comment.

## Renumbered divisions
- None.

## Conventions to add
- None.

## Looks wrong in the original
- Nothing.
