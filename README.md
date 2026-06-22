# Project Tracker

A self-contained, single-file web app for tracking a project portfolio and how far each build has progressed. No install, no dependencies — open `index.html` and it runs.

Built as a personal portfolio/build log: it groups work into an active "build" section and a "shipped" section, breaks each project into checkable steps, and rolls progress up into live stats.

## Features
- Per-project step checklists with a progress bar and auto-derived status (Not started / In progress / Complete).
- Two grouped sections (active builds vs. shipped work), each with its own roll-up.
- Portfolio-wide stats: total projects, in progress, complete, overall percent.
- Target dates with a live T-minus countdown chip.
- Add / edit / delete projects and steps inline; everything persists to the browser automatically.

## Stack
Vanilla HTML, CSS, and JavaScript. State persists to `localStorage`. Monochrome design system (Geist / Geist Mono).

## Run
Open `index.html` in any modern browser (or serve the folder with any static server).

## Status
Shipped and in use.

---
Personal project by Esteban Sanchez.
