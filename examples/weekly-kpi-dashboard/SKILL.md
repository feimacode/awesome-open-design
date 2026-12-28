---
name: weekly-kpi-dashboard
en_name: "Weekly KPI Dashboard"
description: "A one-page weekly numbers report for a leadership glance: four KPI cards, a revenue trend, and an orders chart, built from a small CSV and labelled when the figures are sample data."
en_description: "A one-page weekly numbers report for a leadership glance: four KPI cards, a revenue trend, and an orders chart, built from a small CSV and labelled when the figures are sample data."
category: dashboard
tags: ["dashboard", "KPI", "weekly report", "sample data", "csv"]
od:
  mode: prototype
  surface: web
  preview:
    type: html
    entry: example.html
  design_system:
    requires: false
  example_prompt: "Build a one-page weekly KPI dashboard for Brindle Quay Studio from assets/weekly-kpis.csv. Label the page Sample data. Show revenue, orders, on-time delivery and returns for the latest week against the week before, plus a revenue trend and an orders chart. Keep it to one screen, with no gradients or emoji."
---

# Weekly KPI Dashboard

Make a one-page weekly numbers report from the CSV in this folder. The included page is an exec glance for a made-up studio, Brindle Quay Studio. Every figure on that page comes from `assets/weekly-kpis.csv`. Remixing copies `example.html` and that `assets/` folder together. Do not present these sample figures as a real company's results.

## Workflow

1. Read the CSV. Do not retype or invent rows. The latest week is the last row; compare it with the row before it.
2. If the user has not given real numbers, keep the sample file and put a visible **Sample data** label on the page. If they give real numbers, drop that label and use only their figures.
3. Where a value is missing, write `—` or a labelled placeholder. Do not fabricate a statistic, a company result, or a comparison period.
4. Lay the page out as an exec glance:
   - one headline sentence with the main finding;
   - four KPI cards: revenue, orders, on-time delivery, returns;
   - each card shows a plain label, the value with its unit, the week, and the change against the named previous week;
   - one revenue line chart and one orders bar chart, both drawn from the CSV;
   - the as-of date from the latest `week_ending`.
5. Returns and other "down is better" measures: colour by better or worse, and keep the arrow and the comparison week in text.
6. Write one self-contained `example.html` that opens from disk. Inline the chart SVG and the visible numbers. Do not fetch the CSV at runtime, do not load a chart library, and do not use gradients or emoji icons.
7. Bars start at zero. Label units on the chart title or axis. Keep one accent colour. Check the page at desktop width and at phone width.

## Example

The sample week ending 21 Dec 2026 closed at $22,480 revenue, up 9.0% versus the week ending 14 Dec 2026. Orders were 289, on-time delivery 94.6%, and returns 2.3%. These figures are made up for the gallery and are marked Sample data.
