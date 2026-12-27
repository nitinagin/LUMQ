# Browser acceptance checklist

Use an anonymous test session. No student names, accounts, screenshots of children or analytics.

- Open index.html and course-launchpad.html on a local static server.
- Open Rome City Planner from the library. Choose aqueduct, paved roads, fire brigade; expect 25 / 85 / 65 / 80.
- Refresh after each decision; expect the same step and scores.
- Return to launchpad; expect city progress 3/3.
- Restart; cancel confirmation once, then accept; expect 0/3 and 100 / 40 / 30 / 40.
- Repeat with storage disabled; expect a visible warning and playable session.
- On iPad Safari test portrait and landscape, touch targets, keyboard focus and no horizontal overflow.
- Open Nuclear Fusion conceptual lab and verify feedback and progress.
- Record browser version, viewport, pass/fail and reproduction steps without personal data.

Logic regression: node tests/rome-simulation-check.mjs

Hosting gate: review all tracked files and history for personal information, credentials and third-party assets before enabling any new public hosting. Regent pilot is proposed only; Pepito is scripted, not generative AI. No paid services.

Status: checklist only; browser and device tests not yet executed.
