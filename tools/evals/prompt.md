# Eval Task

{SKILL_PREAMBLE}

DO NOT explore the repository. DO NOT read CLAUDE.md, AGENTS.md, or any files outside the eval and skill directories. DO NOT perform any web searches. You only have the instructions in this prompt.

You will complete ALL phases below in this single session. Do not stop early.

---

## Tooling Notes

- `dh exec` auto-prints every top-level table variable (column types + head rows). You don't need `print()` calls.
- The Bash tool already reports each command's exit code and full output. Don't re-run an unchanged command to grep, tail, or recheck the exit code — the first invocation has everything.

---

## Phase 1: Write Dashboard Script

{TASK_PROMPT}

Write a SINGLE Python script that uses Deephaven APIs:

- Load CSV data using the ABSOLUTE path exactly as given in the task
- Use `deephaven.read_csv()` to load the data into a Deephaven table
- Perform the data analysis described in the task
- Create a `deephaven.ui` dashboard: `dashboard = ui.dashboard(layout())`
- Organize the dashboard with clear labels and logical layout

Example CSV loading — copy the absolute path verbatim from the task prompt above; do NOT invent a different path:

```python
from deephaven import read_csv
data = read_csv("{DATA_DIR}/some-dataset/file.csv")
```

Write the script to: {OUTPUT_DIR}/script.py

---

## Phase 2: Verify Script

Run:

```
dh exec {OUTPUT_DIR}/script.py --timeout 120
```

If it exits 0 with no traceback, render:

```
dh render {OUTPUT_DIR}/script.py --widget dashboard --timeout 30000
```

If either fails, edit the script and re-run. Up to 8 attempts total. Stop once both succeed.
