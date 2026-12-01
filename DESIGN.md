---
name: Warm Heirloom Scrapbook
colors:
  surface: '#fff8f5'
  surface-dim: '#edd5c9'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff1ea'
  surface-container: '#ffeadf'
  surface-container-high: '#fbe4d7'
  surface-container-highest: '#f6ded1'
  on-surface: '#251911'
  on-surface-variant: '#544244'
  inverse-surface: '#3b2d25'
  inverse-on-surface: '#ffede4'
  outline: '#877274'
  outline-variant: '#dac0c3'
  surface-tint: '#994252'
  primary: '#5b1124'
  on-primary: '#ffffff'
  primary-container: '#782839'
  on-primary-container: '#fe92a3'
  inverse-primary: '#ffb2bc'
  secondary: '#8b4b58'
  on-secondary: '#ffffff'
  secondary-container: '#ffaebc'
  on-secondary-container: '#7b3e4b'
  tertiary: '#4b2223'
  on-tertiary: '#ffffff'
  tertiary-container: '#653738'
  on-tertiary-container: '#e0a1a1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9dd'
  primary-fixed-dim: '#ffb2bc'
  on-primary-fixed: '#400013'
  on-primary-fixed-variant: '#7b2a3b'
  secondary-fixed: '#ffd9de'
  secondary-fixed-dim: '#ffb2bf'
  on-secondary-fixed: '#390917'
  on-secondary-fixed-variant: '#6f3441'
  tertiary-fixed: '#ffdad9'
  tertiary-fixed-dim: '#f7b6b6'
  on-tertiary-fixed: '#341011'
  on-tertiary-fixed-variant: '#683a3a'
  background: '#fff8f5'
  on-background: '#251911'
  surface-variant: '#f6ded1'
typography:
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '500'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 26px
    fontWeight: '500'
    lineHeight: 34px
    letterSpacing: 0em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: EB Garamond
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 30px
  body-md:
    fontFamily: EB Garamond
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 26px
  body-sm:
    fontFamily: EB Garamond
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 22px
  script-note:
    fontFamily: Newsreader
    fontSize: 19px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Newsreader
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.08em
  label-sm:
    fontFamily: Newsreader
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-sm: 1rem
  margin: 3rem
  margin-sm: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.75rem
  space-xl: 3rem
---

## Brand & Style

This design system translates the intimate, tactile experience of an heirloom anniversary scrapbook into a responsive digital space. Built around the chronicle of Rasheed & Raghad’s shared history, the interface balances archival warmth with high legibility. 

The aesthetic is Tactile Vintage Romanticism: layered deckled-edge stationery, matte polaroid mounts, aged linen textures, brass paper clips, and translucent floral washi tapes. The design avoids synthetic gradients and sterile neon cues in favor of physical metaphors—sun-bleached cotton paper, hand-pressed botanical pressings, sepia ink, and archival stamps. The emotional response is nostalgic, intimate, enduring, and reverent.

## Colors

The palette reproduces physical pigments: oxidized inks, dried garden roses, pressed petals, and untreated linen papers.

- **Primary (`#782839` - Archival Burgundy):** Used for focal headlines, wax seal accents, key buttons, and active dates. Evokes vintage seal wax and fountain pen ink.
- **Secondary (`#C47B89` - Dusty Rose):** Used for interactive chips, secondary buttons, subtle borders, and flourished underlines.
- **Tertiary (`#D99B9B` - Pressed Petal):** Applied to washi tape overlays, ribbon tags, and warm card hover states.
- **Neutral (`#4A3B32` - Muted Espresso):** The primary reading ink. Replaces harsh synthetic black with aged sepia carbon ink. Darker variant `#2B2118` is reserved for ultra-high-contrast captions and fine details.
- **Atmospheric Backgrounds:** `#FAF6F0` (Pure Warm Cream canvas), `#F4ECE1` (Pressed Linen sheet), and `#EFE5D8` (Aged Parchment card surface).

## Typography

The typographic hierarchy models fine editorial letterpress paired with intimate archival captions.

- **Headlines (Playfair Display):** High-contrast transitional serifs with romantic ball terminals. Used for milestone headers, memory chapter titles, and dates.
- **Longform Body (EB Garamond):** Modeled after 16th-century humanist book fonts. Offers exceptional rhythm and soft contrast, eliminating eye fatigue against parchment tones.
- **Handwritten Notes & Annotations (Newsreader Italic):** Styled with high character slope (`font-style: italic`), looser tracking, and warm tone to emulate inked diary annotations and thank-you notes.
- **Metadata & Labels (Newsreader Small Caps):** Rendered in spaced uppercase (`letterSpacing: 0.08em - 0.1em`) to mimic vintage postal marks, library catalogue stamps, and camera roll timestamps.

## Layout & Spacing

The layout follows an organic, offset fluid grid simulating an artisan scrapbook album opened flat on a wooden table.

- **Grid Architecture:** Desktop runs an asymmetrical 12-column layout allowing polaroids, diary cards, and keepsakes to drift, overlap, and tilt slightly (-2° to +2.5° transforms). Tablet drops to a relaxed 6-column grid; mobile condenses to a single-column diary timeline with balanced edge gutters.
- **Breakpoints:**
  - Mobile: `< 640px` (stacked linear journal layout with vertical stitching line)
  - Tablet: `640px – 1024px` (staggered dual-memory cadence)
  - Desktop: `> 1024px` (multi-layered journal spreads with side margin notes)
- **Rhythm:** Generous macro-spacing (`space-xl`) between chapters creates unhurried visual pacing, while compact micro-spacing (`space-xs`, `space-sm`) clusters pins, tape strips, and photo labels tightly to their parent keepsakes.

## Elevation & Depth

Visual hierarchy does not use cold blur elevations; it uses tactile physical stacking.

- **Deckled Edge Layers:** Backgrounds employ subtly rough, ragged edges using CSS clip-paths (`polygon()`) and delicate textured borders (`1px solid rgba(74, 59, 50, 0.08)`).
- **Polaroid Cast Shadows:** Framed photographs float above paper surfaces using warm, two-tier ambient drop shadows tinted with muted espresso:
  - Base shadow: `0 4px 14px -2px rgba(43, 33, 24, 0.12)`
  - Ambient penumbra: `0 12px 28px -6px rgba(74, 59, 50, 0.08)`
- **Washi Tape Accents:** Semi-translucent overlays (`rgba(217, 155, 155, 0.75)`) placed across photo corners with jagged torn edges, a matte finish, and a soft rim shadow (`0 1px 2px rgba(0, 0, 0, 0.1)`).
- **Paper Clip & Pin Fasteners:** High-z-index skeuomorphic brass fasteners with a pinpoint dark contact shadow (`0 2px 4px rgba(43, 33, 24, 0.25)`), grounding photographs onto diary entries.

## Shapes

Shapes emulate organic, hand-cut materials rather than geometric digital radiuses. A minimal roundedness level (`roundedness: 1` / 4px default) prevents clinical sharpness while preserving the crisp feel of cut linen cardstock.

- **Cards & Backdrops:** 4px radius with uneven sub-pixel box-shadow borders to mimic fibrous paper grain.
- **Polaroid Frames:** 2px corners with thick asymmetrical bottom margins (typical of vintage instant film).
- **Postage Stamps:** Stamp perimeters utilize alternating semicircular serrations (`radial-gradient` masks along the border).
- **Washi Tapes:** Sharp rectangular ends with subtle 45-degree jagged tear masks at both extremities.

## Components

### Polaroid Memory Frames
White-to-ivory matte borders (`#FAF8F5`) surrounding square and 4:3 photographs. The bottom border is extended to 48px to host Newsreader Italic captions and handwritten dates. Polaroids possess intentional subtle rotations (`rotate(-1.5deg)` or `rotate(1deg)`) that gently level out on user hover.

### Buttons & Wax Seals
- **Primary Action (Wax Seal):** Deep archival burgundy circular button with an embossed central monogram or heart, surrounded by an irregular edge mold, casting a soft burnt-amber shadow.
- **Secondary Action (Linen Tag):** Bordered pill button in `#F4ECE1` with a `1px solid #C47B89` stitched perimeter, uppercase letterspaced Newsreader text, and a dusty rose hover tint.

### Handwritten Note Cards & Blockquotes
Set on `#FAF6F0` aged cotton paper cards featuring a faded red-and-blue margin ruling on the left edge. Body typography utilizes Newsreader Italic in deep espresso brown ink (`#2B2118`), closed with personal signatures.

### Memory Timeline Chips & Tags
Luggage-tag shaped badges featuring small brass-ring eyelets on one side. Uses tertiary `#D99B9B` backgrounds with dark burgundy text, tied together with delicate vertical dashed stroke lines that trace the timeline between the 12 memories.

### Input Fields & Guestbook Controls
Text inputs styled as understated stationery lines rather than boxed rectangular inputs: `border: none; border-bottom: 1.5px solid #C47B89; background: transparent;`. Focus states transition to deep burgundy with an ink-feathering glow (`box-shadow: 0 1px 0 #782839`).

### Archival Postage Stamps & Dried Botanical Accents
Decorative stamp badges housing milestone numbers ("Memory No. 01") with perforated outer edges and cancellation ink stamps overprinted at 35% opacity. Sprigs of pressed baby's breath and lavender frame section transitions as lightweight vector watermarks.