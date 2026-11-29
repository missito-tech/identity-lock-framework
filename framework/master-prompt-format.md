# Master prompt format

Use this five-section format for still images. Fill every section. Keep the headings in the prompt so the model can follow the structure.

When you later animate the still, carry the subject, identity-lock, and camera decisions into the [Cinematic Prompt Standard v2.0](image-to-video-standard.md).

## The five sections

### 1. `[SCENE & ACTION]`

Describe the place, the moment, and what the subject is doing. Stay concrete: location, time of day, weather or interior atmosphere, wardrobe and styling, and the subject's pose or gesture.

Do not describe the face here. Face identity belongs only in the next section. If the scene includes other people, say that their faces stay secondary and out of focus, or keep them out of frame.

### 2. `[SUBJECT & IDENTITY LOCK]`

This is the most important section for likeness.

- The uploaded photo is the only face reference.
- The generated face must be a 100% exact face match to that photo.
- Describe only what is not already in the photo and still matters for the shot: age range if useful, hair as it should appear in this scene, wardrobe, and body position.
- Do not invent a new face, blend other faces, or "improve" bone structure, eye shape, or skin texture away from the reference.

A reliable pattern is: one sentence that locks identity to the uploaded photo, then a short physical description that does not compete with the reference.

### 3. `[CAMERA & OPTICAL CLARITY]`

Default still-image camera, unless the shot needs a documented change:

- Camera body: Hasselblad H6D-100c
- Lens: prime lens
- Aperture: f/5.6
- ISO: 64
- Shutter: 1/500s
- Support: tripod-mounted
- Focus: deep focus, both the subject and the meaningful background held sharp

These defaults read like a real stills kit: high resolution, low noise, no handheld sway, and a natural depth of field. If you change lens length, height, or camera angle, state the new values clearly in this section. For video, use the angle and lens choices in the image-to-video standard.

### 4. `[LIGHTING & FINISH]`

Describe the light as a real crew would set it: source direction, quality (soft or hard), color temperature, and what it does on skin and wardrobe.

Default finish for this framework:

- 8K RAW
- Commercial finish
- Vertical 9:16

"8K RAW" here means a clean, high-detail, minimally processed still, not a specific camera file format the model must emulate as a brand. "Commercial finish" means even skin, controlled contrast, and natural color, without a plastic or over-smoothed look. Use 9:16 unless you explicitly need another aspect ratio.

### 5. `[NEGATIVE PROMPT]`

Tell the model what to avoid. Start with the generic list in [`negative-prompts.md`](negative-prompts.md). Add a few shot-specific exclusions only when the scene needs them, such as "no other faces in frame" or "no visible logo."

## Fill-in template

Copy this block and replace the bracketed notes. Keep the section headings.

```text
[SCENE & ACTION]
[Place, time of day, and atmosphere.]
[What the subject is doing, including pose, gesture, and wardrobe.]
[Keep other people out of frame, or say that any background figures stay secondary and out of focus.]

[SUBJECT & IDENTITY LOCK]
The uploaded photo is the only face reference. Match the face at 100% exact likeness. Do not invent, blend, or beautify the face away from the reference.
[Optional: hair as it should appear in this scene, wardrobe, and body position. Do not rewrite facial features.]

[CAMERA & OPTICAL CLARITY]
Photographed on a Hasselblad H6D-100c with a prime lens at f/5.6, ISO 64, 1/500s, tripod-mounted, deep focus.
[Optional: lens length, camera height, and angle if you are departing from a simple eye-level still.]

[LIGHTING & FINISH]
[Light source, direction, quality, and color. How it falls on face, hair, and wardrobe.]
8K RAW, commercial finish, vertical 9:16.

[NEGATIVE PROMPT]
[Paste the generic list from framework/negative-prompts.md, then any shot-specific exclusions.]
```
