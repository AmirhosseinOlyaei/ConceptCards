# Flashcards App Plan

## Goal

Build an accessible, responsive flashcards study app in vanilla HTML and JavaScript, using Tailwind CSS in the browser for a shadcn-inspired visual system and a small stylesheet for coordinated animation states.

## Files

- `index.html`: semantic application shell and browser-loaded Tailwind setup.
- `app.js`: state, persistence, rendering, events, study logic, and import/export.
- `styles.css`: flip animation, reduced-motion behavior, responsive details, and palette theme tokens.
- `README.md`: setup, usage, repository link, and required reflection.

## Architecture

- One versioned application state object.
- Safe LocalStorage load and save helpers.
- Small render functions for decks, cards, study mode, search, progress, and empty states.
- Delegated event handling with keyboard shortcuts and modal focus management.
- Semantic theme tokens that reproduce the shadcn New York visual language.

## Required scope

- Multiple decks with create, rename, and delete actions.
- Cards with create, edit, and delete actions.
- Study mode with flip, previous, next, and shuffle.
- Case-insensitive search within the active deck.
- Persistent decks, cards, and active deck.
- Responsive layout and keyboard-accessible controls.
- Clear empty, validation, and error states.

## Stretch scope

- JSON import and export.
- Again, Good, and Easy spaced-repetition intervals.
- Keyboard shortcuts for flip, navigation, and form submission.
- Per-deck progress and study statistics.
- Light and dark themes across neutral monochrome and color palettes.

## Acceptance checklist

- All required and stretch features work without a build command.
- Refreshing restores valid saved state and safely handles malformed data.
- Keyboard-only operation covers dialogs, study navigation, and forms.
- Focus returns to the triggering control after a dialog closes.
- The layout works on mobile and desktop.
- Reduced-motion preferences disable nonessential animation.
- Rapid navigation produces no console errors or duplicate handlers.
- README contains the required five-point reflection.

## Delivery sequence

1. Build the semantic shell and design tokens.
2. Add deck and card management.
3. Add study mode, keyboard controls, and search.
4. Add persistence and stretch features.
5. Test accessibility, responsive behavior, and recovery paths.
6. Finish the reflection and repository metadata.
