# Generation prompt pattern

Replace the bracketed fields with the current user's content. Remove unused sections. Include exact final wording instead of asking the image model to invent copy.

```text
Create a finished illustrated explainer poster about [SUBJECT].

STYLE:
Use the attached/reference poster only for its visual style: warm off-white
background, thin slightly irregular black outlines, rounded horizontal panels,
friendly clear handwritten print, pale butter-yellow heading highlights, pale
sage callout bubbles, simple flat pastel doodles, and black connecting arrows.
Replace all example subject matter with the content below. Do not copy the
reference's title, itinerary, dates, or travel icons unless explicitly included.
Keep the layout airy and text readable. Avoid gloss, 3D, photography, visual
clutter, heavy textures, neon, and empty oversized headers.

FORMAT:
[ASPECT RATIO]. Opaque background. Exactly [NUMBER] panels.
Short heading on the left of each panel, relevant illustration in the middle,
and concise supporting text on the right. Adapt this arrangement if necessary
to explain a comparison or relationship clearly. Do not crop any labels.

EXACT TEXT:
Title: “[SHORT TITLE]”
Subtitle: “[OPTIONAL SHORT SUBTITLE]”

Panel 1:
Heading: “[HEADING]”
Body: “[EXACT WORDING]”
Illustration: [MEANINGFUL ICONS OR SCENE]
Callout: “[OPTIONAL, USING DIGITS FOR COUNTS]”

[REPEAT FOR ALL PANELS]

Footer: [OPTIONAL SHORT VISUAL RECAP; OMIT WHEN NOT USEFUL]

CHECKS:
Preserve all supplied names, numbers, units, ordering, and distinctions.
Use digits in compact quantity callouts. Include every panel exactly once.
Do not add facts, stray labels, decorative captions, or the phrase “AI slop”.
```

# Targeted edit pattern

```text
Edit this exact selected image. Make ONLY these changes:
1. Replace “[OLD TEXT]” with “[NEW TEXT]” in [LOCATION].
2. [OTHER REQUESTED CHANGE, INCLUDING EVERY REPEATED INSTANCE].

Preserve all other text, illustrations, colors, panel borders, layout, and
dimensions. Do not redesign or add content. Match the original handwritten
lettering and highlight treatment. Remove old lettering cleanly.
```

Use the approved Thanksgiving Trip image as the visual example, not a permanent content template. Its seven itinerary panels and “2 days here” bubbles demonstrate the style; a technical explainer may require fewer panels and different relationships.
