# Nib widths of common broad-edge nibs and pens

Research for issue LydP/calligraphy-sheets#4: *"What are the widths of common broad-edge nibs?"*
Gathered 2026-12-11 to seed the program's nib picker. Terms follow [CONTEXT.md](../../CONTEXT.md): **broad-edge pen**, **nib width** (nw), **nib-width ladder**.

## Summary

- **Brand size numbers are not millimetres.** Mitchell, Leonardt and Speedball use arbitrary numbers. A Mitchell "4" is under 1 mm wide. Only Brause, Tape, Pilot Parallel, Lamy, Sheaffer and most markers are labelled in mm. ([Scribblers](https://scribblers.co.uk/blogs/news/nib-width-sizes))
- **Few manufacturers publish width tables.** I found first-party figures for Pilot Parallel, Lamy, Sheaffer and (via a Speedball poster cited on Wikipedia) Speedball C. Most other figures come from specialist calligraphy retailers. Every figure below says where it comes from.
- **Mitchell Roundhand has two competing tables.** US retailers list size 0 as 3.3 mm and size 6 as 0.6 mm. UK retailers list 3.7 mm and 0.5 mm. Neither cites Mitchell itself. This is the biggest discrepancy in this note.
- **The stroke you get is often narrower than the label.** This holds most for fountain pens and the Parallel. Pilot Parallel strokes run about 0.2–0.3 mm under nominal. "1.1 mm" fountain-pen italics have been measured at about 0.75–0.8 mm on the downstroke.
- **Calligraphers check widths on paper.** They draw a full-width stroke or a **nib-width ladder** and compare it with a ruler, a printed ladder or the model's strokes. The program should treat any picked value as a default that the user can override with a measured width.

Source-type key used in the tables: **M** = manufacturer or official distributor; **R** = specialist retailer listing; **C** = community or reviewer measurement; **W** = Wikipedia citing a manufacturer document.

---

## Dip nibs

### Brause Bandzug (No. 180)

The sizes are labelled in mm. The sources agree on nine sizes. Brause's own site could not be reached (a certificate error), so the figures here come from retailers.

| Size (label) | Nominal mm | Measured / chart mm | Source |
|---|---|---|---|
| 0.5 | 0.5 | 0.5 | R: [Cornelissen](https://www.cornelissen.com/brause-bandzug-nibs.html) (SKU BR18005); chart: [Scribblers PDF](https://cdn.shopify.com/s/files/1/0613/3239/0127/files/Nib_Chart_2025_v2.pdf) |
| 0.7 (also sold as "0.75") | 0.7 / 0.75 | 0.8 | R: Cornelissen BR18007 lists "0.7 mm"; [John Neal](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs) lists "0.75". Scribblers' chart gives 0.8 |
| 1 | 1.0 | 1.0 | R: Cornelissen BR18010; Scribblers |
| 1.5 | 1.5 | 1.5 | R: Cornelissen BR18015; Scribblers |
| 2 | 2.0 | 2.0 | R: Cornelissen BR18020; Scribblers |
| 2.5 | 2.5 | not in chart | R: Cornelissen BR18025; John Neal |
| 3 | 3.0 | 3.0 | R: Cornelissen BR18030; Scribblers |
| 4 | 4.0 | 4.0 | R: Cornelissen BR18040; Scribblers |
| 5 | 5.0 | 5.0 | R: Cornelissen BR18050; Scribblers |

- I found no 3.5 mm Bandzug. Brause's left-hand set uses the same nine sizes ([John Neal](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs)).
- [Yoseka Stationery](https://yosekastationery.com/products/brause-calligraphy-nib-bandzug-set-of-3) calls the 0.7 "a size that is unique to Brause".

### William Mitchell Roundhand (square cut; left oblique uses the same numbers)

The numbers are arbitrary, and a higher number means a narrower nib. **Two incompatible tables are in circulation**, and I found no Mitchell-published table. William Mitchell is now sold under the Manuscript Pen Co. umbrella. Manuscript's site returned 404s and refused connections during this research.

| Size | US retailers (mm) | UK retailers (mm) |
|---|---|---|
| 0 | 3.3 | 3.7 |
| 1 | 3.0 | 3.0 |
| 1½ | 2.5 | 2.4 |
| 2 | 2.3 | 1.9 |
| 2½ | 1.8 | 1.5 |
| 3 | 1.4 | 1.2 |
| 3½ | 1.0 | 1.0 |
| 4 | 0.9 | 0.8 |
| 5 | 0.75 | 0.6 |
| 5½ | 0.675 (John Neal left-hand only) | not listed |
| 6 | 0.6 | 0.5 |

- **US column (R):** [John Neal Books, Round Hand](https://www.johnnealbooks.com/product/mitchell-nibs-round-hand) and [Paper & Ink Arts (left-hand set)](https://www.paperinkarts.com/lhmit2.html). Both give identical values. John Neal says only that "the sizing is different from other nibs" and gives no method.
- **UK column (R):** the [Scribblers nib-width chart PDF](https://cdn.shopify.com/s/files/1/0613/3239/0127/files/Nib_Chart_2025_v2.pdf) (author Simon Rous, 2025). Fred Aldous's Round Hand set listing gives the same values, as quoted in a search-engine excerpt; the page itself returned HTTP 429.
- **Corroboration for the UK column (C):** a nib-comparison chart by Barbara Qualley, posted by the Niagara Calligraphy Guild, equates a 1.5 mm nib with Mitchell #2½, as reported by [Beth Lee (callibeth), 2006](https://callibeth.com/blog/2006/06/19/pen-nib-size-comparison-chart). The original chart page is offline.
- The two columns differ by up to 0.4 mm (sizes 0 and 2), which is 20–25 % at the small sizes. A picker should either flag Mitchell values as approximate or ask the user to measure.
- There are no "0.5" or "4.5" Mitchell sizes. The ticket's "half sizes" are 1½, 2½ and 3½ (plus 5½ at John Neal).

#### Other Mitchell broad lines (UK chart only, R: [Scribblers PDF](https://cdn.shopify.com/s/files/1/0613/3239/0127/files/Nib_Chart_2025_v2.pdf))

| Line | Size → mm |
|---|---|
| Poster | L13 3.0 · L14 4.0 · L15 5.0 · L16 6.0 · L17 7.0 · L18 8.0 · L19 9.0 · L20 10.0 |
| Script | 0.5 → 0.5 · 0.75 → 0.8 · 1 → 1.0 · 1.5 → 1.5 · 2 → 2.0 · 2.5 → 2.5 · 3 → 3.0 · 3.5 → 3.5 · 4 → 4.0 · 5 → 5.0 |
| Italic | 1 → 1.5 · 2 → 1.3 · 3 → 1.0 · 4 → 0.8 · 5 → 0.5 |

### Leonardt Round Hand (Manuscript/Leonardt)

The size numbers are the same as Mitchell's (0, 1, 1½ … 5, 6).

| Size | mm | Source |
|---|---|---|
| 0 | 3.7 | R: [Scribblers PDF](https://cdn.shopify.com/s/files/1/0613/3239/0127/files/Nib_Chart_2025_v2.pdf) |
| 1 | 3.0 | " |
| 1½ | 2.4 | " |
| 2 | 1.9 | " |
| 2½ | 1.5 | " |
| 3 | 1.2 | " |
| 3½ | 1.0 | " |
| 4 | 0.8 | " |
| 5 | 0.6 | " |
| 6 | 0.5 | " |

- [Artlounge](https://www.artlounge.in/manuscript-leonardt-calligraphy-round-hand-nib-reservoir) gives the range as "10 sizes from point width of 3.75 mm to 0.55 mm" (R), which is consistent with the table.
- John Neal sells these as "Hiro/Leonardt Rond" nibs ([John Neal](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs/?page=2)) without widths.

### Tape nibs (Hiro / Leonardt Tape)

The sizes are labelled in mm.

| Size | mm | Source |
|---|---|---|
| 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 4.0 | as labelled | R: [John Neal, Hiro Tape Set of 7](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs) ("Sizes in millimeters (0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 4.0)"). Paper & Ink Arts set N01-S7 lists the same seven, per a search excerpt (the page returned 403) |

Manuscript (manuscriptpen.com) lists "Leonardt Tape Nibs" in "point sizes 0.5 to 4", per a search excerpt. That page returned 404 when fetched.

### Hiro / Leonardt Poster nibs

| Size | mm | Source |
|---|---|---|
| 4, 5, 6, 8, 10, 15 | as labelled | R: [John Neal, Hiro Poster Nibs Set of 6](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs/?page=2): "all six sizes: 4, 5, 6, 8, 10, 15 mm" |

### Nikko, Hiro (other)

Nikko (e.g. Nikko G) and the Hiro 41 and 111 are **pointed** nibs, not broad-edge. They fall outside this project's scope. Hiro's broad-edge products are the Tape, Rond/Roundhand and Poster lines above. ([search summary of John Neal and Paper & Ink Arts listings](https://www.johnnealbooks.com/prod_detail_list/broadedge-nibs/?page=2))

### Speedball C-series (flat / chisel; LC = left-hand)

Speedball's broad-edge line is the **C** series. The A series is square (monoline), the B series round, and the D series oval (discontinued before 2015). Those are not broad-edge in this project's sense.

| Size | mm (Speedball poster via Wikipedia) | mm (UK chart, rounded) |
|---|---|---|
| C-0 / LC-0 | 4.623 | 4.6 |
| C-1 / LC-1 | 3.251 | 3.3 |
| C-2 / LC-2 | 2.718 | 2.7 |
| C-3 / LC-3 | 1.727 | 1.7 |
| C-4 / LC-4 | 1.27 | 1.3 |
| C-5 | 0.6858 | 0.7 |
| C-6 | 0.4064 | 0.4 |

- **W:** [Wikipedia, "Speedball (art products)"](https://en.wikipedia.org/wiki/Speedball_(art_products)), "Broad edge nibs" table. It cites the "Speedball Drawing Lettering Poster" (speedballart.com, retrieved 2021). The poster image now returns an HTML page, so I could not view it directly. The odd decimals are inch conversions (e.g. 0.182″ = 4.623 mm).
- **R:** [Scribblers PDF](https://cdn.shopify.com/s/files/1/0613/3239/0127/files/Nib_Chart_2025_v2.pdf). Its values match the Wikipedia table to 0.1 mm.
- Speedball's 2024 calligraphy brochure says the C-series comes in "(7) nib widths", per a search excerpt. The PDF now returns 404.

### Automatic pens and Coit pens (large lettering)

Automatic pens are sold in inch sizes. The mm values below are exact conversions of those inch sizes, not measurements.

| Size | Nominal | ≈ mm | Source |
|---|---|---|---|
| 1 | 1/16″ | 1.59 | R: [John Neal](https://www.johnnealbooks.com/product/automatic-pen); [Paper & Ink Arts](https://www.paperinkarts.com/automaticpens.html) |
| 2 | 1/8″ | 3.18 | " |
| 3 | 3/16″ | 4.76 | " |
| 3A | 1/4″ | 6.35 | " |
| 4 | 5/16″ | 7.94 | " |
| 4A | 3/8″ | 9.53 | " |
| 5 | 1/2″ | 12.7 | " |
| 6 | 3/4″ | 19.05 | " |
| 6A | 1″ | 25.4 | " |

- Automatic **split** (scroll) pens 7–10 (1/8″, 3/16″, 1/4″, 1/2″) and the five-line scroll pen draw multiple lines ([Paper & Ink Arts](https://www.paperinkarts.com/automaticpens.html)). They are a poor fit for a single-width picker.
- **Coit pens:** I found no current manufacturer or retailer listing with sizes, so I could not verify any widths. They appear to be discontinued or niche, and I recommend leaving them out of the picker.
- **Ruling and folded (Cola) pens** have no fixed edge width. The mark depends on how much of the blade touches the paper. They don't fit a nib-width model and should be left out.

---

## Broad-edge fountain pens

### Pilot Parallel Pen

| Nominal (mm) | Stroke range (mm) | Source |
|---|---|---|
| 1.5 | 0.5–1.3 | M: [Pilot Pen Australia leaflet 2023](https://pilotpen.com.au/files/resources/parallel-pen-leaflet-ppa-2023.pdf) ("available in 6 nib sizes 1.5 2.4 3.0 3.8 4.5 6.0"). Range: R, Cult Pens |
| 2.4 | 0.5–2.2 | M: as above. Range: R, Fred Aldous |
| 3.0 | not stated | M: as above |
| 3.8 | 0.5–3.6 | M: as above. Range: R, Fred Aldous |
| 4.5 | not stated | M: as above |
| 6.0 | 0.5–5.7 | M: as above. Range: R, Cult Pens / Fred Aldous |

- **Measured vs. nominal:** two UK retailers give a widest stroke 0.2–0.3 mm below the nominal width. They give 0.5 mm as the line drawn edge-on ([Cult Pens](https://cultpens.com/products/pilot-parallel-pen), [Fred Aldous](https://www.fredaldous.co.uk/collections/vendors/products/pilot-parallel-pen)). I took these figures from search-engine excerpts because both pages returned HTTP 429 to direct fetches. Pilot's leaflet shows a "Nib sizes and widths of stroke" graphic but has no numbers in its text.
- [JetPens](https://www.jetpens.com/Pilot-Parallel-Pen-1.5-mm-Nib/pd/893) lists the same six widths (R) and puts the corner line at "about 0.5 to 1.0 mm" for every size.
- The four-pen set contains 1.5, 2.4, 3.8 and 6.0. Cap colours are 1.5 red, 2.4 yellow (some sources say orange), 3.8 green and 6.0 blue ([Modulor](https://www.modulor.de/en/pilot-parallel-calligraphy-pen-set.html), R, via search excerpt).
- Pilot Japan's site (pilot.co.jp) did not resolve during this research.

### LAMY joy / Z 50 calligraphy nibs

| Nominal (mm) | Source |
|---|---|
| 1.1 | M: [LAMY calligraphy page](https://www.lamy.com/en-nl/writing-tools/calligraphy): "available in three different nib widths (1.1 mm, 1.5 mm and 1.9 mm)". [LAMY nibs page](https://www.lamy.com/en-de/equipment-accessories/nibs): "LAMY Z 50 nib (available in widths of 1.1, 1.5 or 1.9)" |
| 1.5 | M: as above |
| 1.9 | M: as above |

- The Z 50 nibs also fit LAMY safari, AL-star and other steel-nib LAMY pens. The official pages above name only the joy, so treat the wider fit as common knowledge rather than a sourced fact.
- **Measured vs. nominal (C):** on Fountain Pen Network, one user measured about 0.8 mm for the 1.1 and about 1.1 mm for the 1.5 at light pressure. Another user reported seeing little difference between the 1.5 and the 1.9. These are single-user anecdotes ([FPN thread](https://www.fountainpennetwork.com/forum/topic/171845-lamy-nib-size/), via search summary).

### Sheaffer Calligraphy (Viewpoint / Maxi & Mini kits)

| Grade | Nominal (mm) | Source |
|---|---|---|
| F | 1.0 | M: [Sheaffer Maxi kit page](https://sheaffer.com/products/sheaffer%c2%ae-calligraphy-glossy-black-blue-and-yellow-fountain-pens-maxikit-in-hangsell-f-m-b-nibs): "1 mm (F)/1.5 mm (M)/2 mm (B)" (via search excerpt; direct fetch returned 429) |
| M | 1.5 | M: as above |
| B | 2.0 | M: as above |

An [Office Depot listing](https://www.officedepot.com/a/products/265685/Sheaffer-Calligraphy-Maxi-Kit-Assorted-Colors/) gives 0.8 / 1.3 / 1.8 mm for F / M / B (R). It may describe an older kit. Prefer Sheaffer's current figures.

### Manuscript (Classic / Deluxe calligraphy sets)

| Grade | Nominal (mm) | Source |
|---|---|---|
| Fine | 0.85 | R: [Pullingers, Manuscript Classic set](https://pullingers.com/p/MANMC1185/calligraphy-sets/manuscript/manuscript-classic-calligraphy-set-5-nibs) |
| Medium | 1.1 | R: as above |
| Broad | 1.35 | R: as above |
| 2B | 1.6 | R: as above |
| 3B | 2.2 | R: Dick Blick Deluxe set, via search excerpt (page blocked) |
| 4B | 2.8 | R: Pullingers |

The Manuscript **Scribe** set uses different nibs: 1.5, 2.3 and 2.7 mm (R, Office Depot listing via search excerpt). Manuscript's own site returned 404s and refused connections during this research.

### Other common broad-edge fountain pens (lower confidence)

| Pen | Nominal sizes (mm) | Source |
|---|---|---|
| Rotring ArtPen calligraphy | 1.5, 1.9, 2.3 (a 1.1 is also mentioned) | R: [The Online Pen Company](https://theonlinepencompany.com/rotring-art-pen-calligraphy-set-1-5mm-1-9mm-2-3mm) |
| Kaweco calligraphy nibs | 1.1, 1.5, 1.9, 2.3 | R: [Wonderpens blog](https://wonderpens.ca/blogs/pens-and-things/kaweco-italic-or-calligraphy-nibs-1-1-1-5-1-9-2-3) (title only; page not read) |

**General caveat for fountain-pen italics (C):** [Esterbrook's measured comparison](https://goldspot.com/blogs/magazine/esterbrook-fountain-pen-nib-size-comparison) found that a nib "called a 1.1mm stub … lays a thick downstroke of 0.75mm". The measurement was taken with digital calipers and a jeweller's loupe. Fountain-pen "calligraphy" nibs often have rounded corners and a narrower ink contact than the metal edge, so stroke width undershoots the label.

---

## Broad-edge markers

| Marker | Tip sizes (mm) | Source |
|---|---|---|
| Kuretake ZIG Memory System Calligraphy (MS-3400), double-ended | 2.0 / 5.0 | R: [Scribblers](https://scribblers.co.uk/resources/zig-calligraphy-memory-system-pen-black/) and other retailers, via search excerpt ("dual chisel tips (5.0mm and 2.0mm)"). Some US listings say 2.0 / 3.5, which conflicts |
| Kuretake ZIG Calligraphy II, double-ended | 2.0 / 3.5 | R: [John Neal](https://www.johnnealbooks.com/product/kuretake-zig-calligraphy-ii-marker): "2mm on one end, and 3.5mm on the other" |
| Kuretake ZIG Calligraphy Metallic, double-ended | 2.0 / 3.5 | R: JetPens and [Wallacks](https://wallacks.com/collections/all/products/kuretake-zig-dual-tip-metallic-calligraphy-markers) |
| Speedball Elegant Writer | 1.3 (extra fine), 2.0 (fine), 2.5 (medium), 3.0 (broad) | R: Rainbow Resource, Staples (No. 2881/2882/2883), via search excerpts |
| Sakura Pigma Calligrapher | 1.0, 2.0, 3.0 | R: [John Neal](https://www.johnnealbooks.com/product/sakura-pigma-calligrapher-set-3-blk), [Paper & Ink Arts](https://www.paperinkarts.com/sakcl1.html) |
| Sakura Pen-Touch Calligrapher | 1.8, 5.0 | R: [Royal Talens](https://www.royaltalens.com/brands/sakura/pen-touch/pen-touch-calligrapher/), via search excerpt |

I could not reach Kuretake's own site. Marker tips are felt, so they wear and splay, and the effective width grows with use and pressure. Treat marker sizes as approximate.

---

## How calligraphers measure or verify nib width

1. **Test strokes compared with the model (Johnston, 1906).** In *Writing & Illuminating, & Lettering*, Ch. IV, Edward Johnston describes making trial thick strokes "the full width of the pen nib" on scrap paper. You cut across them and lay the edge against the thickest strokes of the model to judge whether the nib should be wider or narrower. He also measures letter proportions "by the pen nib itself, or by the estimated width of the thick stroke". His example is an *o* about four nib widths high. ([Project Gutenberg #47089](https://gutenberg.org/cache/epub/47089/pg47089-images.html), pp. 82–84)
2. **Nib-width ladder.** Hold the pen with its edge parallel to the writing line and pull short strokes, so each mark is a square one nib width tall. Stack the squares in alternating steps until you reach the hand's x-height, ascender or descender count, then rule guidelines at that height. Sources: The Range's beginner guide, Faber-Castell's lettering basics, and a printable-sheet generator that describes a ladder of "small squares, each as wide as your nib". The generator also uses the reverse check: if your marks fill the printed squares, the sheet matches your nib ([The Range](https://www.therange.co.uk/blog/arts-and-crafts/an-introduction-to-calligraphy), [Faber-Castell](https://faber-castell.com/tutorials/Artists/basic-techniques-lettering), [artincontext.org generator](https://artincontext.org/?p=163803), via search summaries).
3. **Direct measurement of a stroke.** Draw a stroke with the edge square to the direction of travel and measure its width. A ruler works for large nibs. A loupe with calipers or a reticle works for small ones. Esterbrook measured with calipers and a jeweller's loupe ([Goldspot/Esterbrook](https://goldspot.com/blogs/magazine/esterbrook-fountain-pen-nib-size-comparison)). Richard Binder measured round-nib strokes under a 50× microscope with a 0.02 mm reticle and notes that ink, paper, flow and speed all change the result. His [RichardsPens stroke width chart](https://cdn.shopify.com/s/files/1/0808/3652/6390/files/strokewidths.pdf) covers round nibs, not italics.
4. **Why measure rather than trust the label:**
   - Brand numbering is arbitrary ([Scribblers](https://scribblers.co.uk/blogs/news/nib-width-sizes)).
   - Published tables disagree (Mitchell, above).
   - Fountain pens and the Parallel write narrower than nominal (above).
   - Dip-nib edges wear or are re-sharpened.
   - Felt marker tips spread.

### Implications for the picker (not part of the research question)

- A picked nib supplies a starting width. Next to it the program could print a small nib-width ladder at the true chosen width (see CONTEXT.md). The user can then draw over it and switch to a measured width if their marks don't fit.
- For Mitchell (and Leonardt) Round Hand, either show both tables with a warning or pick one and label it "approx." The UK table is corroborated by the Qualley chart and matches the Leonardt values, so it is the safer default.
- Inch-sized pens (Automatic, Speedball's original inch specs) need inch-to-mm conversion at full precision. Round only for display.
