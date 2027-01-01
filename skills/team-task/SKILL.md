---
description: Hands a multi-step goal to the ADA AI team and returns the finished report. Use when the user asks to give work to ADA AI or to a team of specialists.
---

1. Restate the goal in one sentence. If the audience, the deadline or the expected output is missing and would change the result, ask for it once.
2. If the work is for a brand, call `list_brands` and use the matching `brand_id`. Never guess a brand.
3. Tell the user that starting the task uses their ADA AI allowance, then call `start_task` with the goal in `objective` and the background in `context`. Start it only once.
4. Check `get_task_status` at a calm pace. Tell the user which step is running, not every check.
5. When the task is completed, call `get_task_report` and give the report. Keep its notes about missing or unsourced information. Do not fill gaps with your own numbers.
6. If the task fails or stops, say so plainly and show the reason. Do not start it again without asking.
