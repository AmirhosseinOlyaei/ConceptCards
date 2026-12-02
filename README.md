# ConceptCards

Per Scholas 933.4.1 browser study app. No build step.

Run:

```bash
python3 -m http.server 4174 --bind 127.0.0.1
```

Repo: https://github.com/AmirhosseinOlyaei/ConceptCards  
Live: https://perscholas-ai-hub.devartslab.workers.dev/apps/conceptcards/

## Reflection

- AI produced the semantic layout, visual system, CRUD rendering, LocalStorage state, and event wiring; browser QA still exposed keyboard and assistive-technology defects.
- I fixed the hidden card face leaking the answer by syncing `aria-hidden` with the visible face, and fixed Space so focused buttons keep native activation.
- I refactored the due-date formatter into explicit minute, hour, and day branches instead of rounding every sub-day interval to hours.
- Accessibility work included native dialog focus containment, labeled controls, visible focus, focus return, live card-state updates, and safe keyboard shortcuts.
- Better prompts used narrow acceptance criteria: state shape, delegated events, focus return, flip reset, and browser-testable slices.
