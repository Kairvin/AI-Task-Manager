## 2024-03-01 - Date parsing in sort functions
**Learning:** Using `date-fns` functions like `isPast` and `differenceInHours` inside array `sort` comparators is extremely expensive (O(n log n) execution) in JavaScript when operating on medium-to-large datasets.
**Action:** Use the Schwartzian transform (map-sort-map) to calculate the sorting scores *once* per item (O(n)) before sorting, significantly reducing redundant computation overhead.
