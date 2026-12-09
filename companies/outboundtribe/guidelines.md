# Outbound Tribe brand guidelines

Designer reference for Outbound Tribe. `charter.json` is the source of truth and `tokens.css` carries the values for code; this file explains how to use them. Last updated 2026-11-16 (Phase 3 design system).

## 1. Foundation

| | |
|---|---|
| Essence | Outbound that leaves you richer. |
| Positioning | Outbound that leaves you richer. The research, the lists and the relationships stay yours, so the work keeps paying after we stop. |
| Tagline | We build the engine. You own the pipeline. |
| Main call to action | Join the tribe. |
| Personality | Friendly, relaxed, loyal. Serious about the result; fun to work with. |
| Voice | Conversational, concise, light, still professional (`voice/voice-profile.md`, V6). English only for now. |
| Endorsement | "Powered by Stromy", in the footer and on the about page only. |

"Tribe" means a crew working together. It is drawn from the dots of the logo, never from tribal or indigenous cultures.

## 2. Logo

The 2024 logo by Zach: a red disc stepping forward out of two crescents, with "Outbound Tribe" set in Poppins SemiBold. It was redrawn in 2026 without the ®. The ® stays off until the name is registered.

| Use | File | Ground |
|---|---|---|
| Default (stacked, as drawn) | `logos/logo.svg` / `.png` | paper, white |
| Default on navy | `logos/logo-white.svg` / `.png` | navy canvas |
| One line (headers, signatures) | `logos/logo-horizontal.svg`, `-white` | as above |
| Centred (square spaces, posters) | `logos/logo-centred.svg`, `-white` | as above |
| Name first | `logos/logo-trailing.svg`, `-white` | as above |
| Name only | `logos/wordmark.svg`, `-white` | as above |
| Mark only | `logos/mark.svg`, `-white` | as above |
| One colour | `logos/logo-dark.svg`, `logo-mono.svg`, `logo-mono-white.svg` | fax, embossing, one-colour print |
| Icon (red mark on a navy tile) | `logos/favicon.svg`, `favicon-16/32/48/180/192/512.png` | browser tab, LinkedIn page photo, app icon |

- **Clear space:** the height of the front disc on every side.
- **Minimum size:** stacked logo 32 px tall on screen, 12 mm in print; below that use the one-line logo or the icon.
- **Colour:** the mark is always red #EE2E24. The name is navy on light grounds and white on navy.
- **Do not** recolour the mark, add the ®, put the logo on a busy pattern, stretch it, or add effects.

## 3. Colour

Paper first. Pages, documents and email sit on warm paper with navy type. The flat navy canvas is for heroes, slides and social. Red is the one loud colour.

| Role | Hex | Token | Use | On paper |
|---|---|---|---|---|
| Navy (primary) | #222832 | `--color-primary` | type, canvas, buttons on paper | 13.6:1 |
| Red (accent) | #EE2E24 | `--color-accent` | the mark, the lead dot, highlights, large type | 3.8:1, large only |
| Deep teal (secondary) | #1F6F6B | `--color-secondary` | charts, tags, highlights; never a button or link | 5.4:1 |
| Paper (background) | #F7F5F1 | `--color-background` | page ground | |
| Paper band | #ECE8E1 | `--color-background-alt` | bands, flat cards, table stripes | |
| Caption grey | #656A73 | `--color-text-light` | captions, meta, secondary text | 5.0:1 |
| Rule grey | #8A8F98 | `--color-border` | rules, borders, muted marks; never text | 3.0:1 |
| Sand | #CDBA9A | `--color-sand` | fills only: muted bars, quiet bands | 1.7:1 |
| Navy raised | #343B47 | `--color-primary-alt` | hover on navy, raised navy surfaces | |
| Red hover | #CC2219 | `--color-accent-hover` | hover on red elements | |

State colours (all at least 4.5:1 on paper; each has a `-light` fill token):

| State | Hex | Token |
|---|---|---|
| Success | #2E7D4F | `--color-success` |
| Warning | #A15C07 | `--color-warning` |
| Error | #B42318 | `--color-error`. Deeper than the brand red, so an error never reads as branding |
| Info | #2F5D8A | `--color-info` |

Scales `--navy-50…900`, `--red-50…900`, `--teal-50…900` and `--neutral-50…900` are mixed toward paper (light) and ink (dark). Step 500 is the brand value.

**Rules**
- Red never fills a button and is never used for body-size text.
- Teal supports and never leads: if a surface has one colour besides navy, it is red.
- No gradients. Fields stay flat; depth comes from the soft card lift only.

## 4. Typography

One family, the face of the wordmark: **Poppins** (OFL, `fonts/`). The Google Fonts import is `family=Poppins:wght@400;600;700`. Fallback: Arial, Helvetica, sans-serif.

| Level | Token | Size | Weight | Line height |
|---|---|---|---|---|
| Display XL | `--text-display-xl` | 72 px (fluid from 44) | 600 | 1.1, tracking −0.02em |
| Display | `--text-display` | 56 px (fluid from 36) | 600 | 1.1, tracking −0.02em |
| H1 | `--text-h1` | 44 px (fluid from 32) | 600 | 1.2 |
| H2 | `--text-h2` | 34 px (fluid from 26) | 600 | 1.2 |
| H3 | `--text-h3` | 26 px | 600 | 1.2 |
| H4 | `--text-h4` | 20 px | 600 | 1.4 |
| Body large | `--text-body-lg` | 18 px | 400 | 1.6 |
| Body | `--text-body` | 16 px | 400 | 1.6 |
| Small | `--text-small` | 14 px | 400 | 1.4 |
| Label | `--text-label` | 12 px, capitals, tracking 0.12em | 600 | |

- Headings are **sentence case**, semibold, with no extra tracking. Only labels use capitals.
- Body text stays within `--reading-width` (68ch).
- Use 700 only for big numbers in stats.

## 5. Brand elements

### Dot trail (the motif)
The mark's three discs reduced to rhythm: three dots growing forward, radii 3 / 5 / 7.

- **Placement:** a short trail sits under every section title (`.brand-trail`). Full-width dividers add a 1 px hairline after the trail (`.brand-trail--full`; `--motif-line-weight: 1px`, navy 18% on paper, white 28% on navy).
- **Colour:** red on every ground, like the mark. Navy or white one-colour versions only on one-colour surfaces.
- **Rules:** one trail per title; it always grows left to right; never rotated, mirrored or extended past three dots.
- **Files:** `assets/svg/motif-dot-trail.svg` (+ `-navy`, `-white`), `divider-short.svg`, `divider-full.svg`, `divider-full-white.svg`.

### Formation (the tribe element)
A V of dots with the red one leading: the crew going out together.

- **Placement:** on the navy canvas of heroes, slide covers and LinkedIn banners, on the side away from the text. Apply `--pattern-mask` (fades the tile in from 42% to 78% of the width), or keep it to a band with no text. Never behind a headline or body copy: each tile carries red lead dots, and red is the one loud colour.
- **Pattern tile** (220 × 160): `pattern-tile-navy.svg` (white followers at 22%) on the navy canvas; `pattern-tile.svg` (navy followers at 14%) for a quiet paper band.
- **Single formation:** `motif-formation.svg` / `motif-formation-white.svg` for covers and section openers.

## 6. Imagery

**No photography** (Zach's pick on 00d, 2026-11-16). The brand works with colour fields, the formation and big type. If Zach later sends photos of the real crew, imagery is reopened as its own step. Stock photography is never used, nor tribal or indigenous imagery of any kind.

## 7. Iconography

Fine line, square ends (00c I3): 1.5 px stroke, square caps, mitred joins, no fill (`--icon-stroke`, `--icon-cap`, `--icon-join`, `--icon-fill`). Icons are navy on paper and white on navy. They are red only when they stand in for the lead dot (one per surface).

## 8. Components

- **Buttons:** on the navy canvas, white with navy text (00c U6). On paper, the inverse: navy with white text. 4 px corners. Secondary buttons are outlined. Red never fills a button.
- **Cards:** white on paper, 8 px corners, soft shadow `0 8px 24px` navy 8% (00d R2). On hover or focus they rise 2 px. Flat variant: paper band, no shadow.
- **Badges and tags:** labels in capitals. Teal on a light teal fill for categories, navy for brand tags.
- **Tables:** navy header row with white capital labels, paper-band stripes, tabular numbers.
- **Charts:** categorical order navy, teal, bronze #9A7B52, slate #4F6B88, grey #6B7280. Red highlights the one series that matters. Sand is for muted bars. Teal ramp for sequential data; red ↔ teal for diverging. Grid #E2DED6, Poppins 12 px.

## 9. Layout and motion

- **Grid:** 12 columns, 1200 px content, 24 px gutter, page margin 16–64 px, section spacing 56–112 px. Text is left-aligned. Phones get one column with 16 px margins.
- **Motion:** quiet and once. The trail steps in dot by dot (120 ms apart) when a title enters view. On a hero the formation settles into its V once (400 ms). Cards lift on hover. Nothing loops. With reduced motion, everything appears in place.

## 10. Applications (Phase 5, next)

Website ("Join the tribe" as the main call to action), slide deck (navy cover with formation, paper content slides), LinkedIn headers, email signature (one-line logo), business cards. Each is built from these tokens and reviewed on one template board.

## 11. File naming

`logos/<arrangement>[-white].{svg,png}`, `logos/favicon-<px>.png`, `assets/svg/<motif|divider|pattern>-<name>[-white|-navy].svg`, `fonts/Poppins-<Weight>.ttf` with `OFL-Poppins.txt`.
