# awesome-open-design

> **This collection has moved.** New designs go to the [`community/`](https://github.com/feimacode/open-design-agent-kit/tree/dev/community) folder of [open-design-agent-kit](https://github.com/feimacode/open-design-agent-kit) and show in the [Feima Design gallery](https://gallery.feimacode.com/), with a page for each creator. To add yours, read [Create for the gallery](https://github.com/feimacode/open-design-agent-kit/blob/dev/docs/guides/create-for-the-gallery.md), or pick an idea from [Gallery designs wanted](https://github.com/feimacode/open-design-agent-kit/labels/gallery%20designs%20wanted).
>
> This repository no longer takes new designs. The ones here stay, under the same licence. Eleven of them are in the new gallery too. Thank you to everyone who shared a design here.

Community-contributed remixable designs for [Feima Design](https://github.com/feimacode/open-design-agent-kit) (once called OpenDesign Agent Kit).

This repo holds the first **community** pool of remixable example designs, a second catalog alongside the built-in examples that ship inside the VS Code extension. The extension fetches whichever tagged release you (or its default) point it at.

## How this gets consumed

Each tagged release of this repo is a snapshot the extension can fetch at runtime:

- The extension's `openDesign.communityContentRef` setting names a tag from this repo (defaults to the latest tag known at extension release time).
- Running **OpenDesign: Sync Community Designs** (or the extension's own first-run sync) downloads that tag's `examples/` folder into a local cache and merges it into the Gallery, tagged `community` so it's visually distinguishable from the built-in catalog.
- This content is **not reviewed the way the built-in catalog is** — it renders in a slightly more restrictive sandbox and is clearly labeled wherever it appears.

**Using Claude Code, Claude Desktop, Codex or Cursor?** The automatic sync is a VS Code feature, but every design here works in any agent with the kit installed: copy the `example_prompt` from a design's `SKILL.md`, or give your agent the link to its `example.html` and ask it to remix that design with your own content.

**Want a design that isn't here?** [Request one](https://github.com/feimacode/open-design-agent-kit/issues/new?template=design-request.yml) in the kit's repository.

## Examples

<!-- THUMBNAILS:START -->
<table>
<tr>
<td align="center" width="33%">
<a href="examples/ace-tech-20-year-service-certificate"><img src="examples/ace-tech-20-year-service-certificate/thumbnail.png" width="280" alt="Ace Tech — 20-Year Service Certificate"></a><br />
<sub><a href="examples/ace-tech-20-year-service-certificate">Ace Tech — 20-Year Service Certificate</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/achievement-certificate-editorial"><img src="examples/achievement-certificate-editorial/thumbnail.png" width="280" alt="Achievement Certificate — Editorial"></a><br />
<sub><a href="examples/achievement-certificate-editorial">Achievement Certificate — Editorial</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/agent-kit-workflow-poster"><img src="examples/agent-kit-workflow-poster/thumbnail.png" width="280" alt="Four Steps from Prompt to Published — Workflow Poster"></a><br />
<sub><a href="examples/agent-kit-workflow-poster">Four Steps from Prompt to Published — Workflow Poster</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/bike-repair-cafe-launch-poster"><img src="examples/bike-repair-cafe-launch-poster/thumbnail.png" width="280" alt="Bike Repair Café Launch Poster"></a><br />
<sub><a href="examples/bike-repair-cafe-launch-poster">Bike Repair Café Launch Poster</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/birthday-invitation-bold"><img src="examples/birthday-invitation-bold/thumbnail.png" width="280" alt="Birthday Invitation — Bold"></a><br />
<sub><a href="examples/birthday-invitation-bold">Birthday Invitation — Bold</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/bold-birthday-invitation"><img src="examples/bold-birthday-invitation/thumbnail.png" width="280" alt="Bold Birthday Party Invitation"></a><br />
<sub><a href="examples/bold-birthday-invitation">Bold Birthday Party Invitation</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/bookshop-monthly-newsletter"><img src="examples/bookshop-monthly-newsletter/thumbnail.png" width="280" alt="Bookshop Monthly Dispatch — HTML Email"></a><br />
<sub><a href="examples/bookshop-monthly-newsletter">Bookshop Monthly Dispatch — HTML Email</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/business-card-bookbinder"><img src="examples/business-card-bookbinder/thumbnail.png" width="280" alt="Business Card — Bookbinder (front and back)"></a><br />
<sub><a href="examples/business-card-bookbinder">Business Card — Bookbinder (front and back)</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/claude-macos-notification-banner"><img src="examples/claude-macos-notification-banner/thumbnail.png" width="280" alt="Claude macOS Notification Banner"></a><br />
<sub><a href="examples/claude-macos-notification-banner">Claude macOS Notification Banner</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/coding-agent-connectors-poster"><img src="examples/coding-agent-connectors-poster/thumbnail.png" width="280" alt="One Agent, Every Canvas — Connectors Poster"></a><br />
<sub><a href="examples/coding-agent-connectors-poster">One Agent, Every Canvas — Connectors Poster</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/course-completion-certificate-minimal"><img src="examples/course-completion-certificate-minimal/thumbnail.png" width="280" alt="Course-Completion Certificate — Minimal"></a><br />
<sub><a href="examples/course-completion-certificate-minimal">Course-Completion Certificate — Minimal</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/editorial-forest-report-deck"><img src="examples/editorial-forest-report-deck/thumbnail.png" width="280" alt="Editorial Forest — Quarterly Report Deck"></a><br />
<sub><a href="examples/editorial-forest-report-deck">Editorial Forest — Quarterly Report Deck</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/editorial-serif-resume"><img src="examples/editorial-serif-resume/thumbnail.png" width="280" alt="Editorial Serif Resume"></a><br />
<sub><a href="examples/editorial-serif-resume">Editorial Serif Resume</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/fantasy-trading-card"><img src="examples/fantasy-trading-card/thumbnail.png" width="280" alt="Fantasy Trading Card — Front and Back"></a><br />
<sub><a href="examples/fantasy-trading-card">Fantasy Trading Card — Front and Back</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/field-notes-deck"><img src="examples/field-notes-deck/thumbnail.png" width="280" alt="Field Notes — Deck Opener"></a><br />
<sub><a href="examples/field-notes-deck">Field Notes — Deck Opener</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/fracture-bloom-poster"><img src="examples/fracture-bloom-poster/thumbnail.png" width="280" alt="Fracture &amp; Bloom — Exhibition Poster"></a><br />
<sub><a href="examples/fracture-bloom-poster">Fracture &amp; Bloom — Exhibition Poster</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/grid-collage-announcement"><img src="examples/grid-collage-announcement/thumbnail.png" width="280" alt="Grid Collage Announcement Post"></a><br />
<sub><a href="examples/grid-collage-announcement">Grid Collage Announcement Post</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/jewelry-shop-banner"><img src="examples/jewelry-shop-banner/thumbnail.png" width="280" alt="Handmade Jewelry — Shop Banner"></a><br />
<sub><a href="examples/jewelry-shop-banner">Handmade Jewelry — Shop Banner</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/liquid-bg-hero"><img src="examples/liquid-bg-hero/thumbnail.png" width="280" alt="Liquid Background Hero"></a><br />
<sub><a href="examples/liquid-bg-hero">Liquid Background Hero</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/market-stall-story"><img src="examples/market-stall-story/thumbnail.png" width="280" alt="Find Us at the Market — Story"></a><br />
<sub><a href="examples/market-stall-story">Find Us at the Market — Story</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/metrics-deck-dark"><img src="examples/metrics-deck-dark/thumbnail.png" width="280" alt="Dark Metrics — Single Stat Slide"></a><br />
<sub><a href="examples/metrics-deck-dark">Dark Metrics — Single Stat Slide</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/minimal-certificate"><img src="examples/minimal-certificate/thumbnail.png" width="280" alt="Minimal Course Completion Certificate"></a><br />
<sub><a href="examples/minimal-certificate">Minimal Course Completion Certificate</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/modern-wedding-invitation"><img src="examples/modern-wedding-invitation/thumbnail.png" width="280" alt="Modern Wedding Invitation"></a><br />
<sub><a href="examples/modern-wedding-invitation">Modern Wedding Invitation</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/monogram-rule-card"><img src="examples/monogram-rule-card/thumbnail.png" width="280" alt="Monogram + Rule Business Card"></a><br />
<sub><a href="examples/monogram-rule-card">Monogram + Rule Business Card</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/nightlife-gig-flyer"><img src="examples/nightlife-gig-flyer/thumbnail.png" width="280" alt="Nightlife / Gig Flyer"></a><br />
<sub><a href="examples/nightlife-gig-flyer">Nightlife / Gig Flyer</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/now-page"><img src="examples/now-page/thumbnail.png" width="280" alt="Now Page"></a><br />
<sub><a href="examples/now-page">Now Page</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/open-design-agent-kit-launch"><img src="examples/open-design-agent-kit-launch/thumbnail.png" width="280" alt="Open Design Agent Kit — Launch Card"></a><br />
<sub><a href="examples/open-design-agent-kit-launch">Open Design Agent Kit — Launch Card</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/photo-book-food"><img src="examples/photo-book-food/thumbnail.png" width="280" alt="Food Photo Book"></a><br />
<sub><a href="examples/photo-book-food">Food Photo Book</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/photo-book-travel"><img src="examples/photo-book-travel/thumbnail.png" width="280" alt="Cinque Terre — a travel photo book"></a><br />
<sub><a href="examples/photo-book-travel">Cinque Terre — a travel photo book</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/quote-carousel-card"><img src="examples/quote-carousel-card/thumbnail.png" width="280" alt="Quote Carousel Card"></a><br />
<sub><a href="examples/quote-carousel-card">Quote Carousel Card</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/recipe-carousel"><img src="examples/recipe-carousel/thumbnail.png" width="280" alt="Recipe Carousel — Three Square Cards"></a><br />
<sub><a href="examples/recipe-carousel">Recipe Carousel — Three Square Cards</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/seed-swap-flyer"><img src="examples/seed-swap-flyer/thumbnail.png" width="280" alt="Seed Swap — Community Flyer (A5)"></a><br />
<sub><a href="examples/seed-swap-flyer">Seed Swap — Community Flyer (A5)</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/stockpulse-mobile-trading-app"><img src="examples/stockpulse-mobile-trading-app/thumbnail.png" width="280" alt="StockPulse — Mobile Trading App"></a><br />
<sub><a href="examples/stockpulse-mobile-trading-app">StockPulse — Mobile Trading App</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/two-column-mono-resume"><img src="examples/two-column-mono-resume/thumbnail.png" width="280" alt="Two-Column Monochrome Resume"></a><br />
<sub><a href="examples/two-column-mono-resume">Two-Column Monochrome Resume</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/warm-birthday-card"><img src="examples/warm-birthday-card/thumbnail.png" width="280" alt="Warm Birthday Card"></a><br />
<sub><a href="examples/warm-birthday-card">Warm Birthday Card</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/warm-minimal-card"><img src="examples/warm-minimal-card/thumbnail.png" width="280" alt="Warm Minimal Business Card"></a><br />
<sub><a href="examples/warm-minimal-card">Warm Minimal Business Card</a></sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<a href="examples/west-lake-travel-cards"><img src="examples/west-lake-travel-cards/thumbnail.png" width="280" alt="West Lake Travel Guide — Xiaohongshu Cards"></a><br />
<sub><a href="examples/west-lake-travel-cards">West Lake Travel Guide — Xiaohongshu Cards</a></sub>
</td>
<td align="center" width="33%">
<a href="examples/workshop-meetup-flyer"><img src="examples/workshop-meetup-flyer/thumbnail.png" width="280" alt="Workshop / Meetup Flyer"></a><br />
<sub><a href="examples/workshop-meetup-flyer">Workshop / Meetup Flyer</a></sub>
</td>
<td></td>
</tr>
</table>
<!-- THUMBNAILS:END -->

## Structure

```
examples/
  <design-slug>/
    SKILL.md         # frontmatter + workflow instructions, same shape Claude Code skills use
    example.html     # the hand-built, rendered example — this is what gets remixed
    open-design.json # optional: carries the example's starter prompt (od.useCase.query.en)
    thumbnail.png    # auto-generated by CI from example.html — don't add this yourself
```

## Contributing

New designs go to the kit's repository: see [Create for the gallery](https://github.com/feimacode/open-design-agent-kit/blob/dev/docs/guides/create-for-the-gallery.md).

## License

[MIT](LICENSE), except for a design ported from elsewhere, which keeps its original license and attribution. New designs in the kit's repository are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) instead.
