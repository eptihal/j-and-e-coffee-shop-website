# J&€ — Figma Import Guide

## Files
| File | Frame size (px) |
|---|---|
| 01-Home-Desktop-1440.svg | 1440 × 2787 |
| 02-Menu-Desktop-1440.svg | 1440 × 2273 |
| 03-About-Contact-Desktop-1440.svg | 1440 × 2541 |
| 04-Home-Mobile-390.svg | 390 × 3591 |
| 05-Menu-Mobile-390.svg | 390 × 3909 |
| 06-About-Contact-Mobile-390.svg | 390 × 3250 |
| 07-Design-Specs-1440.svg | 1440 × 587 |

Widths are exact (1440 / 390). Heights are the real content heights of each page.
`reference-png/` holds a picture of every frame — compare against it after import.

## Before you import
1. Make sure **Inter** and **Playfair Display** are available in Figma (both are Google Fonts and built in to Figma). If you work in the desktop app, install them locally too.

## Import steps
1. Open Figma and create a file named **J&€ Website**. Add a page called **Design**.
2. Drag all seven `.svg` files onto the canvas (or File → Place image… and select them). Each arrives as one group.
3. For each group: right-click → **Ungroup** once, then select the top group and press **Ctrl/Cmd + Alt + G** (Frame selection) so it becomes a Frame. Rename the frames `Home / Desktop`, `Menu / Desktop`, `About & Contact / Desktop`, the same three with `/ Mobile`, and `Design Specs`.
4. Set each frame's size in the right panel to the sizes above if Figma shows a rounded value. Turn on **Clip content** for every frame.
5. Lay out desktop frames in one row and mobile frames in a second row, 80–120 px apart (same arrangement as the canvas).

## Layer organization (already named inside each SVG)
- `Section / …` — Hero, Best Sellers, Our story, testimonials, promo, etc.
- `Component / Nav Bar`, `Component / Footer`, `Component / Logo`
- `Component / Button — …`, `Component / Tab Pill — …`
- `Component / Menu Card — …`, `Component / Card — …`
- `Component / Input Field — …`, `Component / Contact Form`
- `Image Placeholder — …`
- `Layout / Grid` wrappers

## Turn layers into reusable components
1. Select `Component / Nav Bar` in the Home frame → **Ctrl/Cmd + Alt + K** (Create component). Delete the nav copies on the other desktop frames and drop in instances. Do the same for the mobile nav.
2. Repeat for **Footer**, **Button** (primary and outline variants), **Menu Card** (desktop and mobile variants), **Input Field**.
3. Optional: select a card or nav bar and press **Shift + A** to add Auto layout.

## Text editing
- Text is exported as live text (not outlines), one text layer per line as it appears in the design. Click a layer and type to edit.
- Paragraphs are split by line. To rewrite a paragraph, edit one line, delete the other lines, and set the text box to fixed width with auto height.
- Letter-spaced eyebrow labels are already uppercase text.

## Photos
Gradient `Image Placeholder` blocks mark where photography goes. Select one → Fill → Image, or drop a photo onto it. Keep the corner radius.

## Styles to create (values in the Specs frame)
Colors: #3B2418 Dark Coffee · #5A3825 Espresso · #B98252 Caramel · #F5EBDD Cream · #E8D8C3 Warm Beige · #8A5A2F Caramel Text.
Text: Playfair Display 600 at 64 / 40 / 22 and 20 (prices); Inter 400–600 at 16 and 13 (eyebrow, +0.14em).

## What the export does not carry
SVG has no Auto layout, constraints, variants or Figma styles, so those must be added in Figma (steps above). I tested the SVGs by rendering them in a browser, not in Figma itself; if a font falls back on import, install the two fonts and re-place the file.
