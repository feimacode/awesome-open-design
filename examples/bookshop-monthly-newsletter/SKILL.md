---
name: bookshop-monthly-newsletter
en_name: "Bookshop Monthly Dispatch — HTML Email"
description: "An inbox-safe HTML email newsletter for a small shop, club, or community project: single-column 600px table layout, warm paper-and-ink typography, three hairline-separated update rows, one VML bulletproof button, and a compliant footer."
en_description: "An inbox-safe HTML email newsletter for a small shop, club, or community project: single-column 600px table layout, warm paper-and-ink typography, three hairline-separated update rows, one VML bulletproof button, and a compliant footer."
category: email
tags: ["email", "newsletter", "html email", "bookshop", "monthly update", "editorial", "table layout"]
od:
  mode: prototype
  surface: web
  preview:
    type: html
    entry: example.html
  design_system:
    requires: false
  example_prompt: "Create a short monthly HTML email newsletter for a small neighborhood bookshop (Alder & Ink Books, Issue No. 14, November). Warm paper-and-ink editorial look (off-white #f6f3ee outer background, white 600px sheet, dark ink text, terracotta #8b3a2b accent, Georgia serif headings with Helvetica/Arial body). Include a hidden preheader, a masthead row, one short intro paragraph, three hairline-separated update sections (a new arrival, an evening reading event, and a staff shelf pick), one Outlook-safe bulletproof button to browse the list, and a footer with shop address plus {{view_in_browser_url}} and {{unsubscribe_url}} links. Use table-only layout with inline styles so it survives Gmail, Outlook, and Apple Mail."
---

A single-column HTML email newsletter (`max-width: 600px`) built for real inboxes — Gmail, Outlook desktop and web, Apple Mail, and mobile mail apps.

- **Inbox-safe layout only.** Wrap the email in a `role="presentation"` outer table and a `<table data-od-email role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">` column capped at `600px`. Use table rows and `<td>` padding for spacing. Do not use flexbox, CSS grid, positioning, transforms, CSS variables, SVG, external stylesheets, or scripts.
- **Preheader first.** Place a hidden `<div data-od-preheader>` (35–90 characters) directly inside `<body>` that adds context to the subject line rather than repeating it.
- **Warm paper-and-ink palette.** Off-white outer ground (`#f6f3ee`), crisp white sheet (`#ffffff`), hairline rules (`#e7e2d8`), dark ink (`#1c1917`), muted secondary text (`#57534e`), and one terracotta accent (`#8b3a2b`). Keep text contrast at or above 4.5:1 and avoid gradients.
- **Editorial hierarchy.** Masthead row (shop/club name on the left, issue number and month on the right), one short headline (8 words or fewer) and intro paragraph, then three hairline-separated update rows with uppercase category labels (`12px`), `Georgia` subheadings (`20px`), and `Helvetica, Arial, sans-serif` body copy (`15px–16px`, `line-height: 1.55`).
- **One bulletproof CTA button.** Use a nested table cell with `bgcolor` and an Outlook `<!--[if mso]><v:roundrect>` fallback paired with a standard `<a>` tag.
- **Required footer.** Include sender name, postal address, a brief reason the recipient received the email, and both `{{view_in_browser_url}}` and `{{unsubscribe_url}}` links.

Use the user's real shop/club name, items, dates, and postal address. Where a detail isn't given, write `—` or a clearly-labeled placeholder (`{{unsubscribe_url}}`, `{{view_in_browser_url}}`, `[Street Address]`) rather than inventing real-looking statistics or fake links.

Check the artifact with `check_open_design_artifact` (fixing every `email-*` issue) and export with `format: "email"` to produce the inlined `.email.html` and plain-text `.email.txt` files. Send a test to a real mail client before publishing.