# My Street Counts

An interactive children's e-book (ages 3–5) that combines counting from 1 to 10 with themes of identity, heritage and belonging. Built as a single self-contained HTML file with no dependencies or build steps. Created for ETCH304 *Teaching Literacy and Numeracy in Early Childhood* (Assessment 2).

**Live demo:** https://YOUR-USERNAME.github.io/my-street-counts/

## Overview

A child walks down their street counting the things that make it home — one old gum tree, two flags on a neighbour's door, three ways to say hello, four kinds of bread at the corner bakery — discovering that their neighbourhood is made of many languages, cultures and stories, and that everyone belongs.

Every counting page ends with the refrain: *"This is my street, where I belong!"*

## Features

- **Tap-to-count interaction** — each countable item on a page is clickable; tapping reveals a numbered badge with a bounce animation, updates the page counter, and completing the set triggers a celebration effect
- **Dialogic reading prompts** — an "Ask me!" toggle on each page surfaces an open-ended question designed to prompt adult–child conversation during shared reading
- **Ambient animation** — CSS keyframe animations (waving flags, swaying lanterns, twinkling stars, bobbing characters); respects `prefers-reduced-motion`
- **Counting forwards and backwards** — a recap page has children count back from 10 to 1
- **Navigation** — previous/next buttons, clickable page dots, keyboard arrow keys, and touch swipe support
- **Responsive** — scales from mobile (full-screen) to large desktop displays while preserving the book's aspect ratio

## Learning focus

| Area | Concepts |
|---|---|
| Numeracy | Counting 1–10, one-to-one correspondence, ordinal language, counting backwards, positional language |
| Literacy | Rhyme, rhythm, repeated refrain, prediction, vocabulary, dialogic questioning |
| Humanities and Social Sciences | Personal worlds, heritage, sense of identity, belonging, active citizenship (EYLF Outcomes 1, 2 and 5) |

Inspired by *I'm Australian Too* (Mem Fox), *My Place* (Nadia Wheatley and Donna Rawlins) and *Handa's Surprise* (Eileen Browne).

## Implementation

- Single `index.html` containing all markup, styles and scripts
- Illustrations are hand-built inline SVG; no image assets
- Vanilla JavaScript (no frameworks); page state, count tracking and prompt toggles are handled with data attributes and event delegation
- Typography via Google Fonts (Fredoka, Nunito) — the only external request
- Tested in current Chrome, Edge, Firefox and Safari on desktop and mobile

## Running locally

Clone the repository and open `index.html` in a browser. No server, build tooling or installation required.

```
git clone https://github.com/YOUR-USERNAME/my-street-counts.git
cd my-street-counts
# open index.html in your browser
```

## Usage notes for readers

- Pause at every number and count aloud together, pointing to or tapping each item
- Use the "Ask me!" button to pose open questions (e.g. why does Amir fly two flags? who is in Nana's photos?)
- Connect each page to the child's own street, family and language
- On a second read, try counting backwards from 10

## Author

Written and illustrated by Dehemi Rathnayake — ETCH304 Assessment 2.
