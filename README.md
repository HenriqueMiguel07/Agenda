# Minha Agenda

A daily-routine app (PWA) that organizes the day into time blocks, with tasks inside each block. I built it to plan my own day and keep track of everything, with features I couldn't find in other planner apps. I use it on my iPhone, installed from the browser.

**Live:** https://henriquemiguel07.github.io/Agenda

## Features

- Time blocks with tasks inside each block
- Recurring blocks (daily, weekly or monthly). Edit or delete only one day or that day and all upcoming ones
- Drag-and-drop to reorder tasks
- Notes on each task
- Calendar view, reminders, color themes and a day/night mode
- Works offline after the first visit

## How it works

- **No build step.** A single `index.html` loads React 18, Babel Standalone and Tailwind from a CDN. JSX is compiled in the browser. That keeps deployment simple (GitHub Pages serves the file as is), at the cost of a slower first load.
- **Data stays on the device.** Everything is saved in `localStorage`. There is no server and no account.
- **Offline and updates** (`sw.js`). The service worker uses a network-first strategy: when online, it always fetches the latest version and keeps a copy; when offline, it serves the saved copy, including the CDN libraries. The cache name is versioned (`agenda-v5`), and old caches are deleted when a new version activates. This fixed a bug where the iPhone kept showing an old version after updates.

## Run locally

```bash
git clone https://github.com/HenriqueMiguel07/Agenda.git
cd Agenda
python -m http.server 8000
```

Then open http://localhost:8000. A local server is needed because service workers don't run from `file://`.

## Tech

React 18 · JavaScript · Tailwind CSS · Service Worker · GitHub Pages

---

Feito por Miguel Henrique Cardoso, estudante de Ciência da Computação na UFCG.
