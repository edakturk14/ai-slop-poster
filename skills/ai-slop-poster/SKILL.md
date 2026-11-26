---
name: ai-slop-poster
description: Create and edit playful illustrated explainer posters with handwritten lettering, rounded panels, pastel highlights, simple doodles, and arrows. Use when Eda asks for an AI slop poster, a handwritten infographic or cheat sheet, or the same style as her Thanksgiving Trip poster. Adapt the style to itineraries, technical explainers, processes, comparisons, and notes; treat AI slop as the visual style, not permission for inaccurate content.
---

# AI Slop Poster

Turn the user's material into a finished, readable image in the style of the approved Thanksgiving Trip poster. Create the actual poster, not only a prompt or a layout proposal.

## Reference and defaults

- Inspect `assets/style-reference.png` before the first generation. Use it as the visual anchor when the image tool supports a reference; replace its subject matter with the user's content.
- Read `references/prompt-template.md` for a reusable generation prompt and editing pattern.
- Treat the reference's itinerary, Thanksgiving title, people, and day counts as example content only. Never carry them into an unrelated poster.
- Prefer one portrait poster, approximately 4:5, with an opaque warm off-white background. Adapt the aspect ratio when the user requests it.
- Use a short descriptive title, such as **Thanksgiving Trip**, rather than an elaborate question headline. Add a short subtitle only when it helps orient the reader.
- Use digits in compact callouts: **2 days here**, not **Two days here**.

## Visual recipe

Reproduce these characteristics together:

| Element | Direction |
| --- | --- |
| Background | Warm ivory or cream; flat, clean, and very lightly textured at most |
| Outlines | Thin black hand-drawn lines with slight natural irregularity |
| Typography | Friendly, legible handwritten print; bold larger headings; no cursive body text |
| Highlights | Butter-yellow blobs behind headings; pale sage-green circles or capsules for callouts |
| Layout | Usually 4–7 stacked horizontal panels with rounded black outlines and generous inner padding |
| Panel structure | Short heading on the left; simple subject-specific illustration in the center; concise explanation on the right |
| Illustrations | Small coherent 2D doodles, flat pastel fills, expressive but uncomplicated shapes |
| Connections | Simple black arrows showing actual order or relationships; use a thin vertical divider where helpful |
| Accent colors | Muted terracotta, peach, sage, and soft blue, chosen for the subject |
| Optional footer | Pale sage strip with a short visual recap, usually 3–5 icon-and-label steps |

Keep the feel charming and knowingly earnest. Do not print “AI slop” unless the user explicitly wants those words on the poster. Avoid glossy 3D, photorealistic collage, excessive ornament, neon, heavy gradients, huge blank headers, and tiny overcrowded text.

## Content workflow

1. Extract the subject, requested title, audience, sequence, exact labels, and latest corrections from the conversation or supplied material. Ask only when a missing fact materially blocks the poster; otherwise use sensible design defaults.
2. Group the content into distinct panels. Keep one main idea per panel and usually 1–3 short supporting lines. Combine related steps without silently changing their order or meaning. For excessive content, simplify or split into readable posters rather than shrinking everything.
3. Write the exact text manifest before generating: title, optional subtitle, panel headings, body text, callouts, and optional recap. Use short familiar words. Preserve names, counts, dates, units, and important distinctions. Do not invent activities or claims to fill space.
4. Assign one meaningful illustration or short visual sequence to each panel. For itineraries, preserve day ranges and the relationship between travel legs and sightseeing stops. Use maps only when requested or useful, and do not imply that decorative maps are suitable for navigation.
5. Use the available image-generation tool to create the poster. Follow its current rules for reference inputs and image output. When using the bundled example as a visual reference, explicitly request new subject matter and prohibit copying its travel text. Do not substitute a text response, ASCII diagram, or Python-drawn image for the requested generated artwork. Use appropriate exact rendering tools if the task requires a quantitative chart or scientifically precise diagram.
6. Inspect the output for spelling, omissions, duplicate panels, arrow direction, numeral consistency, and legibility. Check dates and day counts against the user's latest content. Repair material errors with a targeted image edit.
7. Return the finished image with a brief confirmation. Follow the active environment's saving and display rules; avoid duplicate copies or downloads when generated images are already saved and displayed automatically.

## Editing an existing poster

- Use the exact image selected or attached by the user. It takes precedence over the bundled reference and older conversation images.
- Inspect an unseen local source before editing. Use its local path when supported by the image tool.
- Describe the requested edits as a small explicit change list. Preserve the remaining text, illustrations, palette, proportions, and panel structure.
- For repeated text, update every intended instance. For example, replacing **Two** with **2** should change both relevant duration bubbles, without changing unrelated words.
- For crops, actually tighten the composition; avoid filling the removed region with a new empty banner.
- Do not reintroduce previously removed titles, captions, or decorations during later edits.

## Example requests

- “Use AI Slop Poster for this weekend itinerary.”
- “Turn these notes about how inference works into that handwritten cheat-sheet style.”
- “Make the same style as my Thanksgiving Trip poster, but for this product onboarding flow.”
- “Change only the title and use 2 instead of two in the callouts.”
