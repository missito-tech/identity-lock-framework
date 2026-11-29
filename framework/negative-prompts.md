# Negative prompts

Start with this generic list on every still and, when the video model accepts a negative prompt, on the video pass too. Add a few shot-specific exclusions only when the scene needs them.

The goal is live-action realism: a real face, real skin, real optics. The list is written as a single block you can paste.

## Generic list

```text
CGI, 3D render, video game, illustration, cartoon, anime, painting, digital art, plastic skin, wax skin, porcelain skin, over-smoothed skin, beauty-filter skin, airbrushed face, fake skin texture, doll-like face, uncanny valley, warped face, melted face, asymmetrical face, face morph, identity drift, a different person, extra people, extra faces, cloned face, extra eyes, extra fingers, extra limbs, missing fingers, fused fingers, deformed hands, deformed anatomy, bad proportions, crooked teeth, extra teeth, jewelry fused to skin, messy or floating hair artifacts, motion blur, camera shake, zoom, Dutch tilt unless requested, fisheye, oversharpening, HDR halo, oversaturated color, neon grading, bloom, heavy vignette, text, watermark, logo, typography, frame border, collage, split screen, low resolution, heavy compression, noise, grain overload
```

## How to use it

- Paste the block into `[NEGATIVE PROMPT]` in the master format.
- If a model wants comma-separated tags, the block already works that way.
- If a model wants plain English, you can preface it with: "Avoid the following:"
- Do not delete the identity items (`a different person`, `identity drift`, `warped face`) unless you are doing a test that is expressly not likeness-locked.
- Add short, specific exclusions for the shot, such as "no crowd," "no visible brand markings," or "no rain," rather than rewriting the whole list.

## What this list is trying to prevent

- A CGI or illustrated look instead of a photograph
- Plastic or over-processed skin
- Hands, teeth, and anatomy falling apart
- The face drifting away from the uploaded reference
- Extra fingers, extra limbs, or extra people in the frame
- Fake optics: blur, shake, oversharpening, and heavy grading
- Text, watermarks, and graphic-design chrome on the image

This is a starting point, not a guarantee. If a model keeps making the same mistake, add a short phrase for that mistake and keep the rest of the list intact.
