---
name: photo-book-travel
en_name: "Cinque Terre — a travel photo book"
description: "A 24-page square travel photo book on a Lulu hardcover size: five villages in five chapters, from 20 public-domain photos, with captions and a cover."
en_description: "A 24-page square travel photo book on a Lulu hardcover size: five villages in five chapters, from 20 public-domain photos, with captions and a cover."
category: photo-book
tags: ["photo book", "photo album", "travel", "print", "Lulu"]
od:
  mode: prototype
  category: photo-book
  surface: web
  preview:
    type: html
    entry: example.html
  design_system:
    requires: false
  example_prompt: "Make a square hardcover photo book of our trip to the Cinque Terre, one chapter per village, with short captions, ready to print at Lulu."
---

A photo book made with `render_feima_design_photo_book` from the `album.json` and `photos/` beside it (`od.source` in `open-design.json`).

- **With Feima Design in VS Code:** remix it. The kit imports the photos as a photo set, copies `album.json` and renders the book; change it with `edit_feima_design_photo_book`, never by editing the HTML.
- **With any other agent that has the kit:** download this folder, import `photos/` in file name order with `import_feima_design_photos`, set `photoSet` in a copy of `album.json` to the new set's name, and call `render_feima_design_photo_book` with it.

Replace the photos with the user's own before printing: these are 2000 px copies. They are CC0 or in the public domain; `NOTICES.md` lists each one's author, source and licence. `example.html` is the baked render, with small copies of the photos inlined.
