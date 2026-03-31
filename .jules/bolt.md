## 2026-03-31 - [Initial Performance Audit]
**Learning:** Found two clear performance bottlenecks in the augmentation dashboard:
1. The `esc` function uses `document.createElement("div")` and `textContent` for every string escaping. This is executed hundreds of times in loops (479+ rows), causing significant overhead during initial render and filtering.
2. The search input lacks debouncing, triggering expensive filtering and DOM re-rendering on every single keystroke, which is inefficient for a large dataset.

**Action:** Replace DOM-based `esc` with a regex-based version and introduce a 250ms debounce for the search input. Apply the `esc` optimization to all pages that use it.
