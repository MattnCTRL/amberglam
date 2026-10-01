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

## Deploy

    npx vercel --prod
