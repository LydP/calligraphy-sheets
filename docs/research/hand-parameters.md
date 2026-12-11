# Which parameters define a broad-edge hand?

Research for issue LydP/calligraphy-sheets#2. Researched 2026-12-11.

**Question.** What parameters must the program model to describe any broad-edge **hand** well enough to draw its guidelines, **nib-width ladder** and pen-angle indicators on a **practice sheet**? What values do published sources give for the standard hands, so we can seed **preset hands**?

**Short answer.** The guidelines need five numbers: x-height, ascender extension, descender extension, capital height (all in nib widths), and the slant angle. The sheet also needs an interlinear spacing rule. The pen angle doesn't move any guideline, but it is what the pen-angle indicators draw. It has to be a *primary angle plus optional exceptions*, because several hands change angle on purpose. Everything else the sources discuss (branching height, O-form/letter width, serifs and feet, weight) describes letterforms. It belongs with **exemplars**, or at most adds optional extra guides. Published values vary widely, often by 1 nw or 15°, so presets are starting points only. That is consistent with the glossary's definition of a **preset hand**.

---

## 1. Sources and how far to trust them

| Tag | Source | Kind | Notes |
|---|---|---|---|
| **[J06]** | Edward Johnston, *Writing & Illuminating, & Lettering* (1906), [Project Gutenberg #47089](https://www.gutenberg.org/ebooks/47089) | Primary, read in full text | The founding modern text. Gives proportions by measurement (dividers on a model MS), not as round "nw" rules. |
| **[J09]** | Edward Johnston, *Manuscript & Inscription Letters* (1909), [Internet Archive cu31924020596601](https://archive.org/details/cu31924020596601) | Primary, OCR text of the plate notes | First use of the name "Foundational Hand" (Plate 6). |
| **[H30]** | Graily Hewitt, *Lettering for Students & Craftsmen* (1930), [Internet Archive letteringforstud0000hewi_k1v3](https://archive.org/details/letteringforstud0000hewi_k1v3) | Primary, OCR text | Johnston's pupil. Gives pen angles and spacing ratios explicitly. |
| **[W]** | Peter Wilson, `bookhands` METAFONT package docs, [CTAN uncial.dtx](https://tug.ctan.org/fonts/bookhands/uncial/uncial.dtx) | Secondary but original data | Wilson measured photographs of historical manuscripts. It records what scribes *did*, not what teachers teach. He warns his figures "should not be taken too seriously". |
| **[DS]** | De Ann Singh (teacher), class notes: [Italic](http://deannsinghcalligraphy.blogspot.com/2016/11/111416-sinai-temple-fall-2016-class-3.html), [Fraktur](http://deannsinghcalligraphy.blogspot.com/2015/02/january-12-2015-sinai-temple-class-1.html) | Teacher material | |
| **[KSB]** | Katharine Scarfe Beckett, [calligraphy-skills.com Italic](https://www.calligraphy-skills.com/italic-calligraphy.html) | Teacher site | |
| **[LD]** | Lettering Daily, [Italic calligraphy](https://www.lettering-daily.com/italic-calligraphy/) (written with calligrapher Slo.Leecalli) | Hobby/teacher site | |
| **[CP]** | "wolfgangcat", [Pen Angle and Proportion](https://calligraphypen.wordpress.com/2009/01/12/pen-angle-and-proportion/) and [Demystifying Gothic Lettering](https://calligraphypen.wordpress.com/2009/04/13/demystifying-gothic-lettering/) | Hobby blog | Low weight. |
| **[FC]** | Faber-Castell, [Calligraphy alphabet types](https://www.faber-castell.com.my/tutorials/Artists/calligraphy-alphabet-types) | Manufacturer guide | Low weight, no author named. |
| **[HS]** | Handwriting Success (Getty-Dubay publisher), [Capitals and ascenders: how high?](https://handwritingsuccess.com/capitals-and-spenders-how-high/) | Publisher article | Handwriting italic, not formal calligraphy. |
| **[DH]** | David Harris, *The Art of Calligraphy* (DK, 1995) | **Second-hand only** | Seen only as search-engine excerpts of an unauthorised scan. I did not open that scan. Treat these figures as unverified. |

**Gaps (be explicit).** I could not read Harris's *The Calligrapher's Bible*, Noble/Mehigan, Drogin's *Medieval Calligraphy*, Sheila Waters's *Foundations of Calligraphy*, or Fairbank. None has a legitimate full text online. Harris's and Drogin's per-hand specification panels are the most valuable missing data. **If the user owns *The Calligrapher's Bible*, transcribing its spec panel for each hand would replace most of the "commonly taught" figures below.** Where I give a figure without a primary source, it is labelled *second-hand* or *commonly taught (unverified)*.

---

## 2. The parameter set

Legend. **G** = moves or draws a guideline. **L** = drawn on the nib-width ladder. **P** = pen-angle indicator. **E** = exemplar/letterform only (no effect on guidelines). **Varies?** = whether it legitimately changes within one hand.

### 2.1 Core parameters (needed to draw a sheet)

| # | Parameter | Meaning | Unit | Sheet effect | Varies within a hand? | Sources |
|---|---|---|---|---|---|---|
| 1 | **x-height** (body height, "minim height") | Baseline to waist line: the height of *o*, *n*, *x*. It is the hand's main proportion and also sets its weight. | nw; fractional values occur (4.5) | G, L | No (per hand). Teachers often state a *range* (e.g. 4–5 nw), so presets should store one value but may note the range. | [J06] measures the "height of the o", [H30] "height of the body", [W] |
| 2 | **Ascender extension** | Waist line to ascender line (*b d h k l*) | nw above waist line | G, L | Yes, in letterform detail: [J06]/[H30] note *t* is shorter and *f* longer in italic. Also *by layout*: Johnston and Hewitt both shorten stems for close ("massed") spacing and lengthen them for open ("fine") spacing. | [J06] pp. 262–3, 325; [H30] |
| 3 | **Descender extension** | Baseline to descender line (*g p q y*) | nw below baseline | G, L | Same as above. Usually equals the ascender extension but not always: [FC] gives Italic 2 up / 3 down, and [H30] notes MSS with short ascenders but long descenders. | [H30], [FC] |
| 4 | **Capital height** | Baseline to capital line | nw from baseline | G, L | Usually *between* the waist and ascender lines (Italic capitals are "somewhat shorter than the ascending strokes" [LD]). In Johnston's Script I/II pairing, capital height equals ascender height: "the height of *Uncial* o is about equal to the height of the *Half-Uncial* d" [J06 p. 82]. | [J06], [LD], [HS] |
| 5 | **Slant angle** | Lean of the letter axis from vertical. 0° = upright. | degrees from vertical | G (slant lines) | **Can differ for capitals.** Johnston: Italic capitals are "frequently less sloped than the accompanying small-letters" [J06 p. 315]. | [J06], [H30], [DS], [KSB], [LD] |
| 6 | **Pen angle** (nib angle) | Angle of the nib's edge to the baseline. It sets where thicks and thins fall. | degrees from horizontal | P | **Yes, often.** Model it as a primary angle plus named exceptions (see §2.3). | [J06], [J09], [H30] |
| 7 | **Interlinear spacing** (line pitch) | Distance from one baseline to the next | nw, or a multiple of x-height, or "ascenders and descenders just clear" | G (positions the next set of lines) | Per sheet rather than per hand, but each hand has a customary default. | [J06], [H30] |

These are measured in nib widths of the *writing* pen. A nib-width ladder is just these heights stacked in squares at the true pen size, so parameters 1–4 fully determine the ladder.

### 2.2 How ascender and descender heights are measured

Sources mix conventions. The program must store one internally and convert for display and entry:

- **Extension above the waist line / below the baseline.** This is the dominant modern teacher convention. Examples: "5 pen nib widths for the x-height … 3 pen nib widths for the ascenders and descenders" [CP]; "ascender and descender are 2-pen widths" [DS, Fraktur]; Faber-Castell's spec tables [FC]. Lettering Daily's "5:5:5 ratio" for Italic is the same convention, a stack of three 5-nw segments [LD]. The nib-width ladder is drawn this way: it stacks separate ascender, x-height and descender blocks.
- **Total from the baseline.** The older and typographic convention. Johnston measures "the height of the *o* and the *d*" with dividers, so the *d* is a total height from the baseline [J06 p. 72]. Hewitt gives ascender length as a multiple of the o-height measured from the baseline ("as short as one and a half times the height of the o" for dense packing, "one and three-quarters or twice … or even longer" for wide spacing) [H30 ch. on spacing]. Getty-Dubay gives capitals as "1.5 times the height of the lowercase letters" [HS].
- **Ratio to x-height** (Hewitt, HS) rather than nw. This is convertible, since the x-height is known in nw.

**Recommendation:** store `ascender` and `descender` as *extensions in nw* (they map one-to-one onto ladder blocks and teacher specs), store `capital height` *from the baseline*, and let the editor accept either form.

### 2.3 Pen angle: why it needs more than one number

Primary sources say plainly that a hand's pen angle is not always constant:

- **Within-hand exceptions for particular strokes.** Johnston's Script I is written with "approximately horizontal thin strokes", but for "v (w, y) and x, parts of z, &c., it is 'slanted'" [J06 p. 73]. In Square and Rustic capitals "the position is generally uniform, but the slant is increased for all thin stems and the nib moves on to one of its 'points' in making some of the terminals" [J09 Plate 2]. Harris (second-hand) gives Foundational as "about 30°, increasing to about 45° for diagonal strokes" [DH].
- **Two systematic angles in one hand.** Harris (second-hand) describes Rotunda's "double ductus": curves and some uprights at 30°, the remaining strokes with the pen horizontal [DH].
- **Capitals vs. minuscules.** Faber-Castell gives "25° for most capital letters / 30° for lower case letters" for its simple Roman [FC]. Steeper or flatter angles for capitals are common in teaching.
- **Same hand, different historical angle.** Johnston's modern Uncial is a "straight-pen" (0°) form of the later uncials, whereas "the earlier forms were slanted pen" [J09 Plate 3]. Wilson's manuscript measurements give Uncial 30° but "Artificial Uncial" 10° [W].
- **Ranges are normal.** Hewitt: the natural hold puts the edge "at an angle of from 30° to 45° from the horizontal"; historically "from a slight cant of some 10° or 20° … to an angle of even 60°" (Lombardic, early Rustics); "for the 'black letter' an angle of 45° was adopted" [H30 pp. 56–57]. Hewitt also separates **flat-pen** hands (edge parallel to the baseline: later uncial, half-uncial, Anglo-Irish) from **canted-pen** hands (everything else) [H30 p. 56]. That is a useful category for presets.

**Model:** `penAngle: { primary: deg, range?: [min,max], exceptions?: [{ appliesTo: "diagonals" | "capitals" | "thin stems" | free text, angle: deg }] }`. The sheet's pen-angle indicator draws `primary`. It may also draw exception angles as secondary marks.

### 2.4 Interlinear spacing conventions

- Johnston: "The usual distance apart of the writing-lines is *about* three times the height of the letter o", close enough that "the descending strokes of the upper line must 'clear' the ascending strokes of the lower line" [J06 p. 79]. He also says lines of small letters are "commonly ascenders and descenders just clearing" [J06 p. 256]. Lines of capitals are "frequently *half* or *whole* letter-height apart" [J06 p. 256].
- Hewitt: never closer than one body height apart; "most usually on lines three times the height of the bodies (that is the height of o) apart … But four times is also common, and five times not rare, and even six times" [H30 ch. on spacing]. Dense "brick-wall" writing uses about twice the o-height [H30].
- Massed versus fine writing: massed (close) spacing suits "gothic" and black letter hands, with shortened stems. Fine (wide) spacing suits "roman" hands and Italic, with long stems [J06 pp. 262–3]. So a hand's *default* spacing is a property worth storing.

**Model:** `lineSpacing` with a mode of either `"clearance"` (descender of line *n* meets ascender of line *n+1*, plus an optional gap in nw) or a fixed multiple of x-height (default ≈ 3). Clearance is just ascender + x-height + descender + gap, so it follows from parameters 1–3.

### 2.5 Secondary parameters (letterform, not guidelines)

| Parameter | Meaning | Unit | Sheet effect | Notes / sources |
|---|---|---|---|---|
| **O-form / letter width** | Width-to-height proportion of *o*, which "all the curves follow" | ratio, or width in nw | E. Optionally vertical spacing marks or an "o-box" | Johnston's Script I *o* is "approximately *five*" nw wide and "*four*" nw high [J06 p. 84]. Italic letters fit a 2:3 parallelogram [LD]. Roman capitals come in wide classes (width ≈ height: O C G D Q, H A M N T U V Z W) and narrow classes (≈ half: B E F K P R S X Y, I J L) [J09 Plate 9]. Textura's counters ≈ stroke width (commonly taught, unverified). |
| **Branching height** | Where an arch leaves the stem in *n m h b p r* | fraction of x-height | E. Could add an optional faint branch line | Not in the primary sources read. Teacher figures range from about ½ to ¾ of the x-height for Italic. One Italic teacher says *r* "should start to branch closer to the waistline instead of midway" [DS]. Low priority. |
| **Weight** | Stroke thickness relative to letter height | the x-height in nw *is* the weight | none extra | Johnston: "the broader the thick stroke is in proportion to the height of a letter, the more the form of the letter is controlled and affected by the pen" [J06 p. 324]. A heavier variant is a smaller x-height, not a new parameter. |
| **Heads and feet (serifs, entries)** | Entry and exit stroke treatment | category (hook, wedge, lozenge/diamond, hairline…) | E | Part of Johnston's analysis checklist ("'Heads' & 'Feet': character") [J06 p. 72]. |
| **Stem length class** | Short / medium / long stems | category | Defaults for 2/3 | Johnston: stems "as short as half the height of the bodies", "medium … two-thirds of, or equal to, the height of the body" [J06 p. 325]. This is another way to express parameters 2/3. |
| **Arch / letter character** | Round or angular, coupled or separate | category | E | [J06 p. 72] checklist. |
| **Majuscule-only flag** | Hand has a single letter height and no separate minuscule (Roman capitals, Rustic, Uncial) | boolean | G: drop the cap line; x-height = letter height; ascender/descender become short "stem projections" (or 0) | Uncial *d h l p q* project slightly beyond the body (seen in the exemplar figures; teacher blogs give ~1 nw, second-hand). When Uncials are used as capitals with Script I, they sit on the same lines "in spite of their longer stems" [J06 p. 82]. |

Johnston's own nine-point "Method of Analysis" [J06 pp. 71–72] is a useful cross-check that this set is complete. It covers the ruling (double or single lines), round/angular, upright/sloping, coupled/separate, thin-stroke direction (= pen angle), weight, heads and feet, stem length, spacing (letters, words, lines), arrangement, measurements (nib width, height of *o* and *d*, distance between writing lines) and stroke order. Every item that affects a guideline appears in §2.1. The rest are E.

### 2.6 Not hand parameters (keep out of the hand)

Physical nib width (mm), page size, margins, number of lines and fade sequences are **sheet** settings, not hand parameters. The hand stays in nib widths. Ladder geometry (square marks alternating left/right) is a fixed drawing convention.

---

## 3. Representative values per hand (to seed presets)

Heights are in nw. "asc" and "desc" are **extensions** beyond the waist line or baseline. "cap" is measured **from the baseline**. Pen angle is in degrees from horizontal and slant in degrees from vertical. **Bold** marks the suggested preset value. Ranges show disagreement between sources.

| Hand | x-height | asc | desc | cap | Pen angle | Slant | Default line pitch | Sources and disagreements |
|---|---|---|---|---|---|---|---|---|
| **Foundational** (Johnston round hand) | **4** | **3** (≈3⅓ in Johnston's model) | **3** | **6** (some 7) | **30** (diagonals ~45; Johnston's Script I precursor ≈0) | 0 | ≈3 × x (≈10.7 nw in Johnston's model) | [J06] fig. 50 (Script I, "modernised half-uncial"): o = 3/8″, thick stroke 3/32″ → **4 nw**; d = 11/16″ → 7⅓ nw total; lines 1″ apart → 10.7 nw. Script I uses a near-horizontal pen. The *slanted-pen* Foundational Hand is named in [J09] Plate 6. 30° and 30→45° for diagonals per [DH] (second-hand). Teachers also use 4.5 or 5 nw for the x-height (second-hand). Caps 6 vs 7 is unresolved: 6 (= 1.5 × x) is commonly taught (unverified). |
| **Italic** | **5** | **3**–5 | **3**–5 | **7**–8 | **45** (35–45) | **5** (5–7; up to 10) | widely spaced (≥3 × x) | x 5: [DS], [CP], [KSB] ("about 5 nib-widths high"), [LD], [FC]. Historical support: Hewitt reads Palatino's (1588) pen breadth as "about one-fifth the height of the letters' bodies" [H30]. Asc/desc 3 [CP]; 5 [LD]; 2 up / 3 down [FC]. Caps 7–8 [LD], 7 [FC], 1.5 × x = 7.5 [HS]. Pen 45 [DS], [KSB]; 40–45 [LD], [CP]; 35 [FC]. Slant "hardly more than 5°" [H30]; 5 [DS], [KSB]; 5–7 [LD]; 7 [FC]. Capitals less sloped than minuscules [J06]. |
| **Uncial** (majuscule) | **4** (3.5–5) | ~1 (stem projections) | ~1 | = x-height | **20** (0–30, see notes) | 0 | — | Johnston's modern Uncial is straight-pen (0°). The earlier historic uncials were slanted-pen [J09 Plate 3]. Manuscript measurements: 4–5 nw, 30° [W]. Artificial Uncial 10° [W]. A teacher blog gives "4 nib widths … 30°" (second-hand). Other blogs give 0–15° (second-hand). Preset should offer flat (0–10°) and slanted (20–30°) variants. |
| **Half-Uncial** (Insular, Book of Kells style) | **4**–5 (3–6) | ~2–3 | ~2–3 | n/a (unicameral) or Uncial caps | **0** (0–20) | 0 | ≈3 × x | Flat pen for "the half-uncial, the Anglo-Irish" [H30 p. 56]. Johnston's modern half-uncial (Script I) is 4 nw, straight pen, d at 7⅓ nw [J06]. Manuscript: Half Uncial 3–6 nw at 20–30°; Insular majuscule 5 nw at 0–20° [W]. |
| **Roman capitals** (pen-written) | — (majuscule) | — | — | **7** (some 8+) | **30** (25–30); steeper for thin stems / N | 0 | ½–1 × cap height between lines | Johnston: Square capitals "slight slant", with "the slant … increased for all thin stems" [J09 Plate 2]. Wide and narrow letter classes [J09 Plate 9]. 7 nw at 25° [FC]. 7 nw is commonly taught (unverified against Harris). Line spacing per [J06 p. 256]. |
| **Rustic capitals** | — (majuscule) | — | — | **6** (4–7) | **70** (60–85) | 0 | ½–1 × cap height | Johnston: "great slant", increased for thin stems [J09 Plate 2]. Hewitt: about 60° "the position of the pen's edge that performed the early Rustics" [H30 p. 57]. Harris: height "between four and six pen widths, but can reach seven", pen up to 85° for thin verticals [DH] (second-hand). Manuscripts: 4–6 nw at 45° [W]. |
| **Carolingian** (Caroline minuscule) | **3.5** (3–5) | **4** (long) | **4** | ~6–7 | **30** (25–45) | **~5** (slight) | wide | Johnston: "wide letter forms, the wide spacing, the long stems … the slight slope of the letters" [J06 p. 305]. Manuscripts: 3–5 nw at 45° [W]. Hewitt prefers ≤30° angles for their "rounder character of the half-uncials or Caroline hands" [H30 p. 57]. Teacher values not verified. |
| **Textura** (Textura Quadrata) | **5** (4–6) | **2** | **2** | ≈ asc height (7) | **45** (40–45) | 0 | close ("massed") | Hewitt: "generally for the 'black letter' an angle of 45° was adopted" [H30 p. 57]. Johnston: black letter suits massed writing with short stems [J06 pp. 262–3]. 4 nw, asc/desc 2, ≈40° [CP]. Manuscripts: Gothic Textura 3–5 nw at 30–45°; Early Gothic 4–6 nw at 20–45° [W]. |
| **Fraktur** | **5** | **2** | **2** | ~7 | **45** (35–45) | 0 | close | [DS] Fraktur class: 45°, x 5, asc/desc 2. |
| **Rotunda** | **4.5** (4–6) | **2**–3 | **2**–3 | ~7 | **30**, plus horizontal (0°) for some strokes | 0 | moderate | Manuscripts: 4–6 nw at 30° [W]. Two angles ("double ductus") per [DH] (second-hand). |
| **Bâtarde** (Bastarda) | **4** (3–6) | **4**+ (long) | **3**–4 | ~7 | **40** (35–45) | ~5–10 (slight) | wide | No primary source read. Teacher figures (second-hand, via search excerpts): 4 nw guidelines at ~40°, or 45°; examples range 3–6 nw, and a shorter x-height suggests a flatter pen. Low confidence. Verify against Harris or Drogin before shipping. |
| **Humanist minuscule** (optional extra) | 4–5 | ~3 | ~3 | ~6–7 | 30–40 | 0 | wide | Manuscripts [W] only. Johnston's "Roman Small-Letter Hand" [J09 Plate 6]. |

**Caveats for presets.**

1. Pen angles are the least agreed figure. Uncial alone spans 0–30° across sources. This reflects real historical variants, not just noise, so the preset should state which variant it means.
2. Wilson's [W] manuscript measurements differ from modern teaching values: Carolingian at 45°, Rustic at 45°. Prefer teacher values for presets and keep [W] as a note.
3. Fractional x-heights (3.5, 4.5) are common, so the nib-width ladder must draw half-steps.
4. Several values above are second-hand or unverified. They are clearly marked. Harris's *Calligrapher's Bible* would settle most of them.

---

## 4. Suggested data shape (for the planning effort)

```
Hand {
  name
  xHeight: nw                    // G, L
  ascender: nw (above waist)     // G, L
  descender: nw (below baseline) // G, L
  capitalHeight?: nw (from baseline) // G, L; absent for unicameral hands
  majusculeOnly: bool            // G: single letter height, no cap line
  slant: deg from vertical       // G
  capitalSlant?: deg             // optional override (Johnston: italic caps less sloped)
  penAngle: { primary, range?, exceptions?[] }   // P
  penHold?: "flat" | "canted"    // Hewitt's categories; informational
  lineSpacing: { mode: "clearance" | "multipleOfX", value } // G
  // letterform metadata (E), optional:
  oWidth?: nw | ratio, branchHeight?: fraction of x, headsAndFeet?: text, notes, sources[]
}
```

Everything the sheet draws comes from the first nine fields. The rest supports exemplars and the user's notes.
