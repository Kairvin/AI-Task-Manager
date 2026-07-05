## 2024-07-06 - Priority Engine Optimization
**Learning:** The `sortByPriority` function in `src/utils/priorityEngine.js` recalculates the AI priority score on every comparison during the sort. Since `scoreTask` uses `differenceInHours` and Date creation, this becomes extremely slow when filtering and sorting large arrays of tasks.
**Action:** When sorting involves recalculating expensive derivations, mapping the computed values once, performing the sort, and then extracting the original objects (Schwartzian transform) is significantly faster in JS.
