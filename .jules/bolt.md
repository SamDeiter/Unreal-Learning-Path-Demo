## 2025-05-15 - [Regex-based HTML Escaping & Search Debouncing]
**Learning:** In dashboards rendering large datasets (~500+ items), DOM-based HTML escaping (creating a `div` per string) introduces significant overhead compared to regex-based replacement. Additionally, un-debounced search inputs cause expensive full-table re-renders on every keystroke, leading to UI jank.
**Action:** Always prefer regex-based string replacement for high-frequency HTML escaping. Implement a 250ms debounce on search inputs that trigger heavy DOM updates.
