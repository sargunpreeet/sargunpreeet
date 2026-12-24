![Sargunpreet Singh — Full-stack developer](./docs/header.svg)

I like being able to click a number and see where it came from. In my projects, you can trace a sales total back to individual orders or a website score back to the checks behind it.

### [QueryCanvas](https://github.com/sargunpreeet/QueryCanvas) &nbsp;·&nbsp; [Open demo ↗](https://sargunpreeet.github.io/QueryCanvas/)

Explore a spreadsheet, build a dashboard and check the math behind each chart. In the demo, select **Electronics** and open **View rows** to see which orders contributed to the total.

In the full app, Gemini proposes a [query plan](https://github.com/sargunpreeet/QueryCanvas/blob/main/lib/planner.ts). A [TypeScript engine](https://github.com/sargunpreeet/QueryCanvas/blob/main/lib/analytics.ts) validates the plan and calculates the result.

### [SitePulse AI](https://github.com/sargunpreeet/sitepulse-ai) &nbsp;·&nbsp; [Open demo ↗](https://sargunpreeet.github.io/sitepulse-ai/)

Run a website audit, compare mobile and desktop results, and turn a failed check into a task. Try asking the analyst **“What should I fix first?”**

The [audit engine](https://github.com/sargunpreeet/sitepulse-ai/blob/main/lib/inspect.ts) handles page checks and Lighthouse reports. The [analyst](https://github.com/sargunpreeet/sitepulse-ai/blob/main/lib/analyst.ts) supports Gemini and a local classifier.

### Database and C++ projects

- [Restaurant orders](https://github.com/sargunpreeet/Online-Food-Ordering-System) · A MySQL schema with a worked example of joining line items and calculating order totals.
- [Inventory and billing](https://github.com/sargunpreeet/Food-Management-System) · A C++ command-line app that updates stock, applies quantity discounts and flags items for restocking.
