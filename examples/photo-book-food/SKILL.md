---
name: photo-book-food
en_name: Food Photo Book
description: A four-spread, offline food photo book with a quiet editorial layout.
en_description: Create a short food photo book from supplied images, arranging each image in a four-spread story with an offline flip-through preview.
category: photo-book
tags:
  - food
  - photo-book
  - editorial
od:
  mode: prototype
  surface: web
  preview:
    type: html
    entry: example.html
  design_system:
    requires: false
  example_prompt: "Use the photo-book-food starting layout to make a short, offline food photo book from my photos. Tell a visual story across four spreads, preserve the original images' meaning, and include photo credits."
---

# Food Photo Book

Make a concise food story from the supplied photographs. Keep the visual sequence grounded in what can be seen: vegetables, a fruit display, dishes on a table, and sweets. Do not invent a location, date, people, recipe details, or quotations.

## Workflow

1. Read the supplied source and licence notes. Keep a credit for every used photo.
2. Review the photos as a contact sheet. Choose one distinct photo per spread and order them to make a clear visual progression.
3. Resize each photo for the web and remove EXIF, GPS, and other identifying metadata. Keep each exported image below 300 KB.
4. Build a self-contained HTML page with four facing-page spreads, image alt text, readable captions, and keyboard and button navigation. Use relative image paths so it opens directly from disk; use system fonts and no external assets.
5. Check every image path, file size, credit, and navigation state. Verify the page at desktop and narrow widths, and respect reduced-motion preferences.
6. Keep the folder free of thumbnails and unrelated generated assets.

## Example

The included example shows vegetables, a fruit display, dishes on a wooden table, and syrup-glazed sweets. Its captions describe visible details only.
