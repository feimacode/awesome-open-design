---
name: business-card-bookbinder
en_name: "Business Card — Bookbinder (front and back)"
description: "A two-sided 85 × 55 mm business card for a solo craftsperson: cream front with name and one-line offer, deep-green back with four contact lines, and a sewn-spine band that runs off the edge into the bleed. Print-ready with 3 mm bleed."
en_description: "A two-sided 85 × 55 mm business card for a solo craftsperson: cream front with name and one-line offer, deep-green back with four contact lines, and a sewn-spine band that runs off the edge into the bleed. Print-ready with 3 mm bleed."
category: print
tags: ["business card", "print", "freelancer", "two-sided", "bleed"]
od:
  mode: prototype
  surface: web
  preview:
    type: html
    entry: example.html
  design_system:
    requires: false
  example_prompt: "Design a two-sided business card, 85 × 55 mm (format business-card) with 3 mm bleed, for Marta Lindqvist, a bookbinder who makes hand-bound journals and does rebinding and conservation repair. Front: cream paper, small uppercase kicker 'Bookbinding & repair', her name in a serif at about 20 pt, a one-line description, and example.com/marta at the bottom. A deep-green vertical band on the right edge runs off into the bleed and carries five rows of sewing stitches in cream. Back: deep green, a terracotta band on the left edge with the same stitches, a small circled 'ML' monogram, and four labelled contact lines (email marta@example.com, phone +1 555 0100, studio 14 Quarry Lane, Example City, web example.com/marta). No gradients, no emoji, no photos. Export as a print-ready PDF with bleed."
---

# Two-sided business card (85 × 55 mm, print-ready)

Remix this for anyone who needs a plain, well-made card: a freelancer, a repair shop, a studio.

## What to change

- **Name, offer, contact lines.** Replace Marta's details with the person's real ones. If the person hasn't given a phone number, address or URL, leave that row out. Don't invent one; a missing row is better than a fake number.
- **Colors.** Three variables on `:root`: `--paper`, `--ink`, `--accent`. Keep text/background contrast at 4.5:1 or better; the values here are 5.6:1 or higher.
- **The band.** The stitched band is the one decorative idea. Swap it for something that belongs to the person's trade (a rule, a pattern, a mark), but keep it running off the edge so it uses the bleed.

## Keep these

- `format: business-card` (85 × 55 mm) or `business-card-us` (3.5 × 2 in). Each `[data-od-card]` is authored at **trim + bleed** on every side: 91 × 61 mm for `business-card`, 95.15 × 57.15 mm for `business-card-us` (0.125 in bleed). Resize the card and the `.safe` insets together.
- **Safe area.** All text sits at least 3 mm inside the trim, which is 6 mm from the edge of the artwork. Keep it there.
- **Minimum type.** Nothing below 6 pt. The labels use 6 pt uppercase with wide tracking; body lines are 7 pt or more.
- **Two faces.** The front is `data-od-side="front"` and the back is `data-od-side="back"`, in the same file. A print PDF puts the back on the page after the front.
- Corners are cut square. Nothing important sits in a corner.
- Placeholder person only: a made-up name, `example.com`, and a `555 01xx` phone number.

## Check and export

1. Check without writing anything: run the preflight and fix every error (overflow, safe-area, min-type, contrast, bleed-size).
2. Export with `preset: "business-card"` as a PDF. It should have bleed, with the TrimBox at 85 × 55 mm and the BleedBox at 91 × 61 mm.
3. Open the PDF: page 1 is the front, page 2 is the back, and the band runs to the page edge.
4. Colors are RGB. Most print shops convert to CMYK; ask yours if they need CMYK or PDF/X.
