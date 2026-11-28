# Gemini prompt: Huddle brand assets

Paste everything inside the box below into Google Gemini (task mode) in one message.

```text
You are a senior brand designer. Create a complete, consistent brand asset set for "Huddle", a web app for small-group video calls (up to 8 people) with live chat. Generate EVERY image listed below as a separate image, in the same visual style, and label each one with its file name.

BRAND IDEA
"Huddle" means a small group leaning in close. The feeling is warm, calm, friendly and modern — like friends gathered in a circle. Not corporate, not techy-cold, not cartoonish.

LOGO MARK (the core of everything)
Three soft, rounded "head" shapes (simple circles, no faces) gathered in a tight ring, leaning toward a shared centre. The negative space in the middle forms a small rounded play/video triangle (or a small speech bubble). It must read as "people in a circle" first and "video / talk" second. Built only from circles and rounded corners. Flat vector, no 3D, no bevels, no shadows, no outlines. Must stay recognizable at 16x16 pixels.

WORDMARK
The word "huddle" in lowercase, geometric rounded sans-serif in the style of the font Outfit, SemiBold weight, slightly tight letter spacing. Spell it exactly: h-u-d-d-l-e.

COLOURS (use only these)
Indigo #6366F1 (primary), Violet #8B5CF6, Periwinkle #818CF8, Live green #10B981, Coral #F43F5E, Amber #F59E0B, Night navy #0B0D1A (dark background), Ink #1E1B4B (dark text on light), Mist #F5F3FF (light background), White #FFFFFF.
Brand gradient: Indigo #6366F1 to Violet #8B5CF6 at 135 degrees.

ILLUSTRATION STYLE (for illustrations only)
Flat-soft vector illustration. People drawn as simple rounded shapes like the logo heads: circle heads, soft rounded bodies, no detailed faces (at most two small dot eyes). Diverse skin tones and hair shapes. Palette from the colours above on a dark navy #0B0D1A scene, with soft gradient glows in indigo and violet. Lots of empty space, calm composition. NO text, letters or numbers inside illustrations. NO UI screenshots, NO logos of other companies.

GENERATE THESE (one image each, keep the exact file names):
1. logo-mark.png — the logo mark alone, filled with the indigo-to-violet gradient, centered, transparent background, square 1024x1024.
2. logo-mark-white.png — the same mark in solid white, transparent background, 1024x1024.
3. logo-horizontal-dark.png — mark on the left + "huddle" wordmark in white on the right, for dark backgrounds, transparent background, wide 2000x600.
4. logo-horizontal-light.png — same lockup with the wordmark in Ink #1E1B4B, for light backgrounds, transparent background, 2000x600.
5. app-icon.png — the white mark centered on a rounded-square tile filled with the indigo-to-violet gradient (corner radius about 22% of the width), 1024x1024, no other elements.
6. favicon.png — a simplified, bolder version of the mark (thicker shapes, less detail) in the brand gradient on a transparent background, 512x512, must be readable at 16x16.
7. hero-illustration.png — login page artwork: six friendly rounded people in a loose circle, each inside a soft rounded video tile, tiles floating and slightly overlapping, small green "live" dot on one tile, gentle indigo/violet glow behind, dark navy #0B0D1A background, 1600x1200, landscape.
8. empty-waiting.png — one rounded person sitting relaxed next to an empty rounded video tile with a small clock or three dots, calm "waiting for others" mood, transparent background, 800x600.
9. empty-chat.png — two soft rounded speech bubbles (indigo and periwinkle), one empty, with a tiny sparkle, "no messages yet" mood, transparent background, 800x600.
10. camera-off.png — a friendly rounded person shape behind a soft rounded video frame with a small coral "camera off" slash symbol, calm and not alarming, transparent background, 800x800.
11. og-card.png — social share banner: dark navy #0B0D1A background with a soft indigo/violet glow, the horizontal logo (mark + "huddle" in white) on the left, a small cluster of three rounded video tiles with rounded people on the right, and the tagline "Your circle, face to face." in white under the logo, 1200x630.
12. bg-pattern.png — seamless tileable dark texture: night navy #0B0D1A with a very subtle scattered pattern of tiny rounded dots and thin rings in #272C4D (barely visible), 1024x1024. It must tile without visible seams.

RULES FOR ALL IMAGES
- Same style, colours and shapes across every image so they look like one brand.
- Flat vector look, crisp edges, no photo realism, no noise, no watermarks, no mockups (no phones, laptops or paper).
- Only the og-card and the two horizontal logos contain text; spell "huddle" and "Your circle, face to face." exactly.
- Where I ask for a transparent background, give a true transparent PNG. If you cannot, use a plain solid #FF00FF magenta background instead so it can be removed cleanly.
```

## After generating

1. Download each image and save it in `public/brand/` with the file name Gemini labelled it with.
2. Check the logos: "huddle" is spelled correctly, the mark is centered, and it still looks like three heads when shrunk to a tiny size.
3. If one image comes out off-style, regenerate just that one with: *"Regenerate only <file name>, same brand rules as before, fix: <what's wrong>."*
4. Tell Claude when the files are in `public/brand/`. Claude will trace the logo mark into a crisp SVG for the UI and wire the images into the redesign.
