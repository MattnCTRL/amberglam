# AmberGlam

A single-page autumn photo grader, branded AmberGlam. Pick photos from the camera roll, shade them
with warm autumn light, adjust, and save them back.

Everything runs in the browser — no upload, no server, no account. `index.html`
is the entire application.

## How the grade works

Per pixel, in order:

1. exposure x white balance (1-D LUT per channel, linear unless something clips)
2. foliage hue shift + vibrance + saturation (HSV round trip)
3. contrast curve (1-D LUT)
4. split tone — cool shadows, warm highlights
5. faded-film lift and gain
6. sun glow (screen blend)
7. vignette
8. grain
9. strength mix back toward the original

The foliage step is the autumn one: hues between 42 and 185 degrees are pulled
toward amber (38) through rust (14), weighted so yellow-greens land warmer than
deep greens. Nothing past 185 degrees is touched, which is what keeps sky and
water from turning orange, and the saturation guard keeps greys neutral.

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
- **Backgrounds**: 16 built-in colours and textures, or one of her own photos --
  uploaded or taken from the ones already loaded -- with opacity, blur, zoom and
  a dim/lift pass, and a toggle for whether the background takes the same autumn
  grade as the photos. The preset is always painted underneath, so opacity has
  something to blend against. Her background is graded small for the preview and
  large only at export, the same split the photos use.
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

The autumn grade applies to every photo in the collage. Each photo is graded
once into an offscreen canvas and cached against the current settings, so the
layout controls redraw without re-grading; changing a look slider rebuilds it.
On export each photo is re-rasterised at roughly the size its cell will
actually show, rather than grading full resolution for a thumbnail.

Two traps worth remembering, both already paid for once in this codebase:
`requestAnimationFrame` does not fire in a backgrounded tab, so the collage
scheduler races a 250ms timeout against the frame; and a render requested while
one is in flight is queued rather than dropped, or the preview silently stops
tracking its controls.

## Deploy

    npx vercel --prod
