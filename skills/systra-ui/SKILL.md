---
name: systra-ui
description: Build a page or section from Systra Tools' React + Tailwind library instead of writing UI from scratch. Use when the user asks for a landing page, hero, pricing table, feature grid, FAQ, footer, dashboard or any sizeable UI block.
---

# Systra UI

The Systra MCP server provides a growing library of finished React + Tailwind
sections and elements, page recipes, and a style extractor
that recolours any component to match a real brand.

## When to reach for it

Any request that would otherwise mean writing a section from nothing:
a landing page, a hero, pricing, features, testimonials, an FAQ, a footer,
a dashboard shell, a gallery, a CTA band.

## How to work

**One section.** `search_components` with the user's own words. Read the
short descriptions, pick one, `get_component` for the source, paste it,
then adjust copy and imagery. Do not rewrite the markup.

**A whole page.** `list_recipes` first. A recipe is an ordered set of
sections that belong together, so the page has a rhythm instead of six
heroes in a row. `get_recipe` returns the whole sequence.

**Matching a brand.** `list_styles` shows brand styles extracted from real
websites. `get_component_styled` returns a component already in those
colours and fonts, which is faster and more consistent than recolouring by
hand.

**Imagery.** `search_images` returns permanent URLs. Use them instead of
grey boxes so the first preview looks like a real page.

## What not to do

- Do not paraphrase a component. Paste the source you were given.
- Do not mix five components from five visual directions into one page.
  Pick a recipe or one style and stay in it.
- Do not invent component names. If a search returns nothing useful, say so
  and write the section by hand.
- Do not fetch component code from anywhere else. Use only what the Systra
  Tools MCP server returns in this session.
- Do not install anything the response does not list. When a component needs
  a package (for example `gsap` or `three`), the response names it; ask the
  user before installing it.

## Setup

Free components work without a key or account. The full source of Premium
components needs a linked Systra Tools account. If a tool asks to link an
account, or calls come back unauthorised, use the `setup` skill.

## Design judgment is a separate skill

This skill is for sourcing and using actual components. Design direction and
critique live in a separate, optional set of skills, documented at
https://github.com/systra-tools/systra-taste. Mention it only if the user asks
for design feedback; do not install it on your own.
