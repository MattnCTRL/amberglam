# AmberGlam

A single-page photo studio, branded AmberGlam. Pick a vibe, pick photos from the camera roll,
grade them, compose them, and save them back.

Everything runs in the browser — no upload, no server, no account. `index.html`
is the entire application.

## Vibes

The app started as one autumn filter. It is now sixteen of them, and the autumn one
is just the first entry in a table. A **vibe** does not bring a new renderer: it
repoints the same eighteen controls somewhere else.

| Seasons | Occasions | Anytime | Retro |
| --- | --- | --- | --- |
| Autumn | Christmas | Everyday | Thrift Shop |
| Winter | Halloween | Noir | Y2K Flash |
| Spring | Sweetheart | Pastel | Neon Nights |
| Summer | Party | Coastal | Technicolor |

Each one declares:

- **`engine.shift`** — the headline hue move. A source window (which may wrap past
  360°), a target hue ramp across it, how hard the saturation and value are paid
  out once a pixel arrives, and a *landing* window saying where "arrived" counts.
  Autumn reads greens and answers amber; Christmas reads them and answers fir.
- **`engine.wash`** — a second band of the same shape, with an optional hue pull.
  Autumn bleaches sky to cream, Y2K electrifies it, Noir uses it to open up skin.
- **`engine.keep`** — a wrapped polyline of `[hue, keep]` stops saying which hues
  "Dusty colour" may not drain: autumn's rusts, neon's magenta, Christmas's red
  and green.
- **`engine.tone`** — the colour of the sunbeam, the split tone and the halation.
  Winter's beam is cold, Christmas's is candlelight, Neon's is a sign off-frame.
- **`words`** — what the four renameable controls are called here. The dial that
  says "Autumn leaves" under Autumn says "Holly" under Christmas and "Frost"
  under Winter, with a matching glyph.
- **`theme`** — the palette the whole page repaints to, including a hue rotation
  applied to the illustration behind it so she is not autumn brown under a
  winter palette.
- **`presets`** — five to seven looks, and the collage backdrops that suit it.

Adding a vibe is one entry in `VIBES`. Nothing else changes.

### Two things the hue engine had to learn

**Direction.** Dragging a green to rose the short way round goes through yellow,
and a photo caught halfway is olive. Sweetheart sets `dir: 1` and goes the long
way instead, past teal, blue and violet — every one of which is a colour someone
would keep.

**Resolution.** The hue tables hold one entry per whole degree, but hue is
continuous. Reading the nearest bin turned a ten-degree feather into a ten-step
staircase and banded smooth sweeps of foliage; the pixel loop interpolates
between the two neighbouring bins instead.

The autumn vibe is the original filter, to within 4/255 on the worst channel of a
random-noise test image (mean 0.05) — the residue of that one-degree quantisation.

## How the grade works

Per pixel, in order:

1. exposure x white balance (1-D LUT per channel, linear unless something clips)
2. the vibe's hue shift + wash + hue-selective mute, then vibrance and saturation (HSV round trip)
3. contrast curve (1-D LUT)
4. split tone — shadows one way, highlights the other, in the vibe's colours
5. faded-film lift and gain
6. halation (screen blend, tinted by the vibe)
7. vignette
8. grain
9. strength mix back toward the original

What a pixel *is* is judged from the untouched original, not from the
white-balanced copy: white balance rotates hue, so a warm grade would otherwise
drag sea-teal (168°) down into the green window (~135°) and paint the ocean
orange. A saturation gate keeps greys and skin out of every hue-selective step.

Exports are processed in horizontal bands with a yield between each one, so a
12 MP photo does not lock up the phone.

## Two paths

The landing asks which it is before any photo is picked, because the two want
different things from the picker: **One photo** opens a single-select picker and
lands in the editor; **A collage** opens a multi-select one and lands in collage
mode. The collage cap is not a taste call -- it is `max(cells)` across the
layouts, so the picker can never take more photos than any collage could show.
Switching to Collage with fewer than two photos opens the picker instead of
tiling one photo into every cell.

## Collage

Reached from the Edit / Collage switch in the header once photos are loaded. It composes the loaded photos onto a single canvas and exports one
JPEG at 3000px on the long edge.

- **41 layouts** in eight families: Simple, Grid, Feature, Mosaic, Story,
  Scrapbook, Film, Shapes. Each is declared as normalised `[x, y, w, h]` cells
  with optional rotation and a shape (`rect`, `circle`, `arch`, `pill`), so a
  new one is a single line of data rather than new drawing code.
- **Backgrounds**: 23 built-in colours and textures, or one of her own photos --
  uploaded or taken from the ones already loaded -- with opacity, blur, zoom and
  a dim/lift pass, and a toggle for whether the background takes the same grade
  as the photos. The preset is always painted underneath, so opacity has
  something to blend against. Her background is graded small for the preview and
  large only at export, the same split the photos use. Each vibe names the
  backdrops that suit it; they seed the default and weight **Surprise me**.
- **6 frame styles** (including a polaroid card and a gilt
  hairline), **6 canvas ratios**, and sliders for spacing, corner radius and
  outer margin.
- **Text** is a floating object, not a fixed caption: drag it anywhere on the
  collage, set its size, turn it to any angle, and pick its colour, in four type
  styles. It is drawn last with no clip active, so it always sits above the
  photos, their frames and the backdrop. Hit testing transforms the pointer into
  the text's own rotated space, so a sideways label is grabbed where it looks,
  not where an unrotated box would be. Letter spacing is applied by hand because
  canvas `letterSpacing` is not universal yet.

  Its position, size, rotation and colour live as flat keys on the collage state
  rather than a nested object, because that state is cloned with
  `Object.assign` and a nested object would be shared between a reset and the
  live state.
- **Per cell**: drag to pan, a zoom slider, and arrows to change which photo
  sits in that slot.
- **Surprise me** reshuffles layout, backdrop, frame, ratio, spacing and photo
  order together, biased toward layouts that suit the number of photos loaded.

The grade applies to every photo in the collage. Each photo is graded
once into an offscreen canvas and cached against the current settings, so the
layout controls redraw without re-grading; changing a look slider rebuilds it.
The cache key carries the vibe id as well as the settings, because a vibe changes
the engine without changing a single slider — and switching vibe throws the cache
away, so it has to schedule a real regrade rather than the cheap layout-only
redraw. On export each photo is re-rasterised at roughly the size its cell will
actually show, rather than grading full resolution for a thumbnail.

Two traps worth remembering, both already paid for once in this codebase:
`requestAnimationFrame` does not fire in a backgrounded tab, so the collage
scheduler races a 250ms timeout against the frame; and a render requested while
one is in flight is queued rather than dropped, or the preview silently stops
tracking its controls.

## Deploy

    npx vercel --prod

The social card is generated, not hand-edited: open `ogsrc/og.html` at 1200x630,
screenshot it to `og.png`, and convert that to `og.jpg`.
