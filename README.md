# Flashcards Study App

A browser-based flashcards app for Per Scholas activity 933.4.1, An AI Coding Challenge.

## Status

Implemented and locally verified. See [`PLAN.md`](./PLAN.md) for the agreed scope and acceptance checklist.

## Run

No build step is required. Serve the folder or open `index.html` in a modern browser.

```bash
python3 -m http.server 4174 --bind 127.0.0.1
```

Then open `http://127.0.0.1:4174/`.

Tailwind CSS and the Geist font load from public CDNs. An internet connection is needed for the complete visual presentation; the application logic itself is plain HTML, CSS, and JavaScript.

## Features

- Multiple decks with create, rename, delete, and active-deck persistence.
- Cards with create, edit, delete, front/back text, and duplicate-safe IDs.
- Study mode with flip animation, previous/next navigation, shuffle, and reset-on-navigation behavior.
- Case-insensitive search within the active deck.
- LocalStorage persistence with versioning, safe parse fallback, saved active deck, study statistics, palette, and theme preference.
- JSON import and export for decks.
- Simple spaced repetition with Again, Good, and Easy intervals.
- Keyboard shortcuts: Space to flip, ArrowLeft/ArrowRight to navigate, Enter to submit forms.
- Native modal dialogs with keyboard focus containment, Escape close, and focus return.
- Neutral monochrome default palette plus the original color palette, each with light and dark themes; system preference applies until the theme toggle is used. Reduced-motion support and responsive sidebar layout.
- Empty, validation, error, progress, and due-card states.

## Assignment

The original assignment is preserved in [`../assignment.md`](../assignment.md).

## Repository link

[github.com/AmirhosseinOlyaei/flashcards-app](https://github.com/AmirhosseinOlyaei/flashcards-app)

## Reflection

- AI saved the most time on the first-pass semantic layout, reusable visual system, CRUD rendering, LocalStorage state shape, and repetitive event wiring. Browser verification was still necessary because a visually complete result can hide keyboard and assistive-technology defects.
- One AI bug I identified was that both sides of the flip card remained exposed to assistive technology, so the answer was available before the card flipped. I fixed it by synchronizing `aria-hidden` with the visible face and adding a live text update. Browser testing also caught Space being intercepted on focused buttons; the shortcut now preserves native button activation.
- A code snippet I refactored for clarity was the due-date formatter. The revised version makes minute, hour, and day branches explicit instead of rounding every sub-day interval to hours:

```js
function formatDue(stat) {
  if (!stat || !stat.reviews) return "New";
  const remaining = Number(stat.dueAt) - Date.now();
  if (remaining <= 0) return "Due now";
  if (remaining < 3_600_000)
    return `Due in ${Math.max(1, Math.ceil(remaining / 60_000))}m`;
  if (remaining < DAY_MS) return `Due in ${Math.ceil(remaining / 3_600_000)}h`;
  return `Due in ${Math.ceil(remaining / DAY_MS)}d`;
}
```

- The accessibility improvements I added were native `<dialog>` focus containment, visible focus styles, labeled form controls, focus return after dialog close, screen-reader-only card state updates, and keyboard shortcuts that do not override normal button behavior.
- Prompt quality improved when broad requests were replaced with narrow acceptance criteria: name the state shape, require delegated events, require focus return, require flip reset on navigation, and ask for browser-testable output one slice at a time.
