# Build two independent lists

First index occurrences in reading order. Include parenthetical mentions, footnotes, captions, lists of appendices, links and ranges. Store section plus paragraph or page and a short exact phrase. Assign local occurrence IDs R1, R2 even for repeated mentions.

Then inspect each supplied object. Assign neutral IDs F1, F2 independent of its public label. Record filename, internal heading, version, visible contents, nested labels and release status. A single PDF may contain several appendices. One appendix may span several files. Record those relationships explicitly.

Join only after both passes. Preserve unmatched rows on either side. Treat translations and revised forms as separate versions until their equivalence is documented. Never deduplicate from filenames alone.
