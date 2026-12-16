# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
Problem: `total_scores` returned cumulative totals across students because the `total` variable was not reset for each student.
Cause: `total` was initialized outside the outer loop, causing it to carry over between iterations.
Fix: Initialize `total = 0` inside the outer loop for each `marks` list.
Commands: `python app.py`, `python checks.py`, `python regression_check.py`.
Limit: non‑integer input not tested.
