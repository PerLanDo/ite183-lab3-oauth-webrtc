# Huddle brand guide

## The idea

**Huddle** = a small group leaning in close. The product is a group video call for up to 8 people, so the brand is about *closeness, warmth and being in the same room*, not "enterprise meetings".

- **One-line pitch:** Your circle, face to face.
- **Tagline options:** "Lean in." · "Your circle, face to face." · "Meet like you're in the same room."
- **Personality:** warm, calm, friendly, quietly confident. Never corporate, never loud.
- **Voice:** short sentences, second person ("you"), plain words. Say "Join", "Leave", "Your camera is off", not "Initiate session" or "Media stream unavailable".

## Logo concept

**The mark:** three soft, rounded "head" shapes (circles) gathered in a tight ring, leaning toward a shared centre. Together their negative space forms a small **rounded play/video triangle** or a **speech-bubble** in the middle. It reads as *people in a circle* first, *video/talk* second.

- Built from circles and rounded corners only (matches the Outfit font).
- Works in one colour, at 16 px (favicon) and 512 px (app icon).
- App icon: the mark in white on an indigo-to-violet rounded square.

**Wordmark:** "huddle" in lowercase, Outfit SemiBold, slightly tight letter spacing (-2%). Lowercase feels friendly and informal.

**Lockups:** horizontal (mark left, wordmark right) and stacked (mark above wordmark).

**Clear space:** at least the height of the "h" around the logo. **Don't:** stretch it, add drop shadows, put it on busy photos, recolour it outside the palette.

## Colour

Dark-first (video looks best on dark), with a light variant for the login page and documents.

| Token | Hex | Use |
|---|---|---|
| `--brand-indigo` | `#6366F1` | Primary brand colour, primary buttons, focus ring |
| `--brand-violet` | `#8B5CF6` | Gradient partner for the app icon and hero glow |
| `--brand-periwinkle` | `#818CF8` | Secondary accents, links on dark |
| `--live-green` | `#10B981` | "Live" status, Join button, speaking ring |
| `--alert-coral` | `#F43F5E` | Leave call, mic/camera off, errors |
| `--warm-amber` | `#F59E0B` | Connecting / warnings |
| `--night-950` | `#0B0D1A` | App background (dark) |
| `--night-900` | `#11142A` | Panels |
| `--night-800` | `#1A1E38` | Cards, controls |
| `--night-700` | `#272C4D` | Borders |
| `--mist-50` | `#F5F3FF` | Light background (login on light, docs) |
| `--ink-900` | `#1E1B4B` | Text on light |
| `--slate-400` | `#94A3B8` | Muted text on dark |

**Brand gradient:** `linear-gradient(135deg, #6366F1 0%, #8B5CF6 100%)`. Use it for the app icon, hero glow and the brand mark tile only, not for every button.

**Contrast:** white text on `#6366F1` is 4.5:1+ for bold UI text. Use `#0B0D1A`-dark text on `#10B981` buttons.

**Participant avatar colours** (initials when there is no photo): `#6366F1`, `#EC4899`, `#14B8A6`, `#F59E0B`, `#3B82F6`, `#8B5CF6`, `#F43F5E`, `#22C55E`.

## Typography

| Role | Font | Weights |
|---|---|---|
| Headings, wordmark, numbers | **Outfit** | 500, 600, 700 |
| Body, UI labels, chat | **Work Sans** | 400, 500, 600 |

Google Fonts: `https://fonts.googleapis.com/css2?family=Outfit:wght@500;600;700&family=Work+Sans:wght@400;500;600&display=swap`

Scale (px): 12 · 14 · 16 (body) · 20 · 24 · 32 · 48 · 64. Line height 1.5 for body, 1.1 for big headings.

## Shape, depth and motion

- **Corners:** 12 px controls, 18 px video tiles and panels, 999 px pills. Everything is rounded, nothing sharp.
- **Depth:** soft UI: subtle layered shadows, thin 1 px borders, light glass blur only on overlays (name labels, lobby card).
- **Motion:** 150–250 ms ease-out for UI; tiles fade and scale in when someone joins. Respect `prefers-reduced-motion`.
- **Icons:** Lucide-style line icons, 2 px stroke, rounded caps. No emoji as icons.

## Illustration style

Flat-soft vector illustrations: rounded people shapes made of simple circles (like the logo heads), no facial features or just tiny dot eyes, indigo/violet/green/coral palette on dark navy, soft gradient glows, generous empty space. Friendly and inclusive: varied skin tones and hair shapes, no text inside illustrations.

## Asset list (to generate with Gemini, see `gemini-prompt.md`)

Save the files in `public/brand/` with exactly these names:

| File | Size | What |
|---|---|---|
| `logo-mark.png` | 1024×1024, transparent | The three-heads mark alone, gradient |
| `logo-mark-white.png` | 1024×1024, transparent | Same mark, all white |
| `logo-horizontal-dark.png` | 2000×600, transparent | Mark + "huddle", white text (for dark backgrounds) |
| `logo-horizontal-light.png` | 2000×600, transparent | Mark + "huddle", ink text (for light backgrounds) |
| `app-icon.png` | 1024×1024 | White mark on indigo→violet rounded square |
| `favicon.png` | 512×512 | Simplified mark, bold, readable at 16 px |
| `hero-illustration.png` | 1600×1200 | Login page art: a circle of people on video tiles |
| `empty-waiting.png` | 800×600, transparent | "Waiting for others to join" |
| `empty-chat.png` | 800×600, transparent | "No messages yet" |
| `camera-off.png` | 800×800, transparent | Friendly "camera is off" scene |
| `og-card.png` | 1200×630 | Social share / README banner |
| `bg-pattern.png` | 1024×1024, seamless | Subtle dark texture of tiny rounded dots/rings |
