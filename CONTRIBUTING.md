# Contributing a design

**This repository no longer takes new designs.** They go to [open-design-agent-kit](https://github.com/feimacode/open-design-agent-kit) and show in the [Feima Design gallery](https://gallery.feimacode.com/), with your name on them and a page of your own.

- [Create for the gallery](https://github.com/feimacode/open-design-agent-kit/blob/dev/docs/guides/create-for-the-gallery.md) says what makes a good one, which pictures and fonts are fine, and how to send it in.
- [Gallery designs wanted](https://github.com/feimacode/open-design-agent-kit/labels/gallery%20designs%20wanted) has ideas to start from.

## If you had a design in progress here

The design itself doesn't have to change. In the new repository:

| Here | There |
|---|---|
| `examples/<name>/example.html` | `community/designs/<name>/index.html` |
| Pictures and data files | `community/designs/<name>/assets/` |
| `SKILL.md` and `open-design.json` | `design.json`, with the title, a description and the prompt as `brief` |
| MIT | CC BY 4.0: anyone can use and change it, with credit to you |

Start your branch from `dev`, and open the pull request into `dev`.

## Designs already here

They stay under this repository's [MIT license](LICENSE), except for a design ported from elsewhere, which keeps its original license and attribution.
