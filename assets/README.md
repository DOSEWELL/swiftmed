# assets

## portrait.jpg

The storyteller's photo. Drop it in here as `portrait.jpg` and the story picks
it up automatically — it becomes the byline avatar and the full-bleed photo
layer behind all five slides, re-graded per slide (warm on slide 1, drained and
red on the price-hike slide, bright on the discovery slide, blurred behind the
CTA).

If the file is absent the page detects it and falls back to the gradient-only
treatment, so the story never renders broken.

- **Format:** JPG (or swap the `src` in `index.html` for WebP/PNG)
- **Ratio:** anything — it is cropped to 9:16 with `object-fit: cover`
- **Size:** 1080×1920 or larger is plenty; compress it, it loads on mobile
- **Framing:** the crop is anchored by `--portrait-pos` in `index.html`
  (currently `50% 18%`). Raise the second value to push the face down the
  frame, lower it to pull the face up.

Only use a photo you have the rights to, and only attach the story's
first-person copy to someone who actually consented to it.
