# Identity Lock Framework

An open-source prompt framework from the MISSITO Method, built by MISSITO TECH.

Use it to keep a real person's face consistent across AI image and video generations, with live-action realism standards for camera, lighting, and cleanup.

## What it is

This is a structured prompt framework, not a model and not an app.

You start with an uploaded photo of a real person. That photo is the only face reference. Every still and every video prompt then follows the same five-section format, so likeness, camera language, and finish stay aligned from the first frame to motion.

The framework covers:

- A master prompt format with a dedicated identity-lock section
- A cinematic image-to-video standard with locked-off camera language
- A reusable negative prompt list for a live-action, non-CGI look
- Fill-in-the-blank templates you can copy into any model that accepts text prompts

## Who it's for

Independent creators who want photoreal, consistent likeness without a studio budget. If you generate stills and then animate them, this gives you one shared language for both steps.

## Quick start

1. Read [`framework/master-prompt-format.md`](framework/master-prompt-format.md) and copy the fill-in template.
2. Put your subject description in `[SUBJECT & IDENTITY LOCK]`. State clearly that the uploaded photo is the only face reference and that the result must be an exact face match.
3. Keep the default camera and lighting standards unless your shot needs a change, and note any change in the prompt.
4. Paste the generic list from [`framework/negative-prompts.md`](framework/negative-prompts.md) into `[NEGATIVE PROMPT]`. Add shot-specific exclusions only when needed.
5. Generate the still. When you are happy with the likeness, move to [`framework/image-to-video-standard.md`](framework/image-to-video-standard.md), pick one mood preset and one camera angle, and write a single plain-text English prompt for the video model.
6. Use the examples in [`templates/`](templates/) if you want a ready-made starting point.

## Repository structure

- [`framework/master-prompt-format.md`](framework/master-prompt-format.md) — five-section master prompt for stills, with explanations and a fill-in template
- [`framework/image-to-video-standard.md`](framework/image-to-video-standard.md) — Cinematic Prompt Standard v2.0 for turning a locked still into video
- [`framework/negative-prompts.md`](framework/negative-prompts.md) — generic negative prompt list for live-action realism
- [`templates/`](templates/) — fill-in-the-blank example prompts for generic subjects
- [`examples/`](examples/) — sample outputs will be added here later

## How it works with open models and on fal

The prompts are written in plain English and are model-agnostic. Use them with open image and video models, or with hosted endpoints.

On fal, a typical path is:

- **Images:** [FLUX1.1 pro ultra](https://fal.ai/models) in raw mode, which aims for a less processed, more natural still
- **Video:** Wan in reference-to-video mode, starting from the locked still

Keep the same identity-lock language and camera standard in both steps so the face stays consistent from the still into motion. You can adapt the wording to other open models; the structure stays the same.

## Contributing

Improvements are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to suggest changes.

## License

This project is licensed under the MIT License. Copyright (c) 2026 MISSITO TECH. See [`LICENSE`](LICENSE).

## Credit

Built by MISSITO TECH.

Founder: Michael T. Stratton

Contact: info@missito.co
