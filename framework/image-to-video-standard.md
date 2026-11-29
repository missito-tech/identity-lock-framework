# Cinematic Prompt Standard v2.0

Use this standard after you have a still you trust. The still carries the identity lock. The video prompt should preserve that face, keep the camera locked off, and add only natural motion.

Write one single plain-text English prompt. Do not output a shot list, a numbered breakdown, or multiple alternative prompts. The model should receive one paragraph it can run as written.

## Rules that always apply

1. **Locked-off fixed camera.** The camera does not pan, tilt, dolly, zoom, rack focus, or drift. It is as if the head is locked on a tripod. Any sense of cinema comes from subject motion, light, and environment, not from camera moves.
2. **Natural subject and environment micro-movements only.** Think breath, a blink, a small weight shift, hair or fabric moving, leaves, dust, steam, or light changing slightly. Do not add action that would change the face or break the still's composition.
3. **One mood preset.** Choose one of the five presets below. Do not mix presets in the same prompt.
4. **One dramatic camera angle.** State the angle, an explicit camera height, and the lens. Use one of the options in the angle list. The camera stays fixed at that position for the whole clip.
5. **Identity stays locked to the reference still or uploaded photo.** Say that the face must remain a 100% exact match. Do not age, restyle, or "improve" the face in motion.

## Mood presets

Pick one.

### Nature

Quiet outdoor life. Soft natural light, gentle air, and small environmental motion: leaves, grass, water, or fabric. The feeling is calm and observed, not staged. Keep color natural.

### Ritual / Spiritual

A held, ceremonial stillness. The subject is present and composed. Motion is slow and intentional: breath, a small hand movement, candlelight, incense, or cloth. Light should feel focused and reverent, never chaotic.

### Noir

Low key light, deep shadow, and controlled highlights. The world feels night-time or interior, with practical lights, haze, or a hard key if it fits. Motion stays small and tense: a glance, smoke, or a curtain. Keep the look photographic, not graphic-novel.

### Epic

Scale and dignity, still with a locked camera. The subject feels grounded in a larger space: sky, architecture, landscape, or a wide interior. Light can be bold (late sun, volumetric rays) but the camera does not move. Micro-movement should feel weighty, not busy.

### Horror

Dread without a camera trick. Hold a fixed, uncomfortable frame. Use shadow, practical light, and very small motion: a flicker, a shift in the dark, steam, or a slow change in the subject's face and breath. Do not add jump scares, monsters rushing the lens, or shaky-cam.

## Camera angles

Pick one. Always write the height and the lens in the prompt.

| Angle | Height | Lens | Use it when you want |
| --- | --- | --- | --- |
| Eye-level | Subject eye height | 50mm | Intimacy and a natural conversational frame |
| Low angle | About 50cm above the ground | 24mm | Power, stature, or a slightly heroic stance |
| High angle | About 4m above the ground | 35mm | Vulnerability, isolation, or a watching-from-above feel |
| Overhead | Directly above the subject | State the lens, 35mm is a solid default | A plan view or ritual / formal arrangement |

The camera is fixed at the chosen position. A wider lens (24mm) will show more ground and sky; a 50mm will feel closer to the face. Do not add a second angle in the same prompt.

## Fill-in template

Copy this and replace the bracketed notes. Then delete the headings so the final output is one plain-text English prompt.

```text
A locked-off, tripod-mounted shot of [subject], held on a still camera with no pan, tilt, dolly, or zoom. The uploaded reference still is the only face reference; keep a 100% exact face match for the whole clip. [One-sentence scene and action, including wardrobe and place.] Mood: [Nature / Ritual and Spiritual / Noir / Epic / Horror], expressed through [specific light and environment cues]. Camera angle: [eye-level at eye height, 50mm / low angle about 50cm off the ground, 24mm / high angle about 4m up, 35mm / overhead, 35mm], fixed for the entire shot. Motion is limited to natural micro-movements: [breath, blink, hair, fabric, leaves, dust, flicker, or similar]. Live-action photographic finish, natural skin, no CGI look.
```

## Example shape (generic, not a real person)

The following is a shape you can adapt. It is not a real result.

A locked-off, tripod-mounted shot of a young adult standing at the edge of a quiet spruce forest at first light, wearing a heavy wool coat. The uploaded reference still is the only face reference; keep a 100% exact face match for the whole clip. Mood: Nature, expressed through pale dawn light, soft mist between the trees, and a slow drift of air through hair and coat. Camera angle: eye-level at eye height, 50mm, fixed for the entire shot. Motion is limited to natural micro-movements: a calm breath, a blink, mist shifting, and a few branches moving in the background. Live-action photographic finish, natural skin, no CGI look.
