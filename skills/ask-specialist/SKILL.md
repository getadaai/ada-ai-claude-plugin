---
description: Gives one focused job to a single ADA AI specialist, such as a copywriter or an SEO specialist. Use when the user wants one expert output and not a full team task.
---

1. Pick the specialist that fits the job. If two fit equally well, ask which one.
2. Call `run_specialist` with a complete `prompt`: the goal, the audience, the format and any facts that must be used.
3. Read the output with `get_specialist_result` and the returned run ID.
4. Return the output as written. Mark anything the specialist flagged as uncertain.
