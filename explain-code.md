---
name: explain-code
description: "explain a file or function — imports table, per-function breakdown, invariants, cross-references"
trigger: /explain-code
---

# /explain-code

Explain a file or a specific function using a fixed set of analysis patterns. Always produce the same structured output regardless of language or domain.

## Usage

```text
/explain-code
/explain-code file_path
/explain-code file_path::function_name
```

## Output pattern

### For a full file

**1. Imports table**

| Import | What it is | Used for |
|---|---|---|

Include every import.

Rules:
- For standard-library modules, say `stdlib`.
- For third-party imports, describe the package/class briefly.
- For internal imports, describe the specific class/function and where it lives in the project.

---

**2. Top-level types / dataclasses**

For each `@dataclass`, `TypedDict`, `NamedTuple`, `Enum`, or plain class that is not the main class:

- One sentence on what it represents
- Field table:

| Field | Type | Purpose |
|---|---|---|

- Note invariants, for example:
  - write-once fields
  - nullable only for a specific platform
  - mutually exclusive fields
  - required before persistence

---

**3. Main class / module overview**

One paragraph covering:

- What problem this file solves
- What it owns
- What it does **not** do
- Which other files call into this one, if visible
- Which files/modules this one calls, if visible

---

**4. Per-function breakdown**

For every function or method, in source order:

**`function_name(params)`**

- **Purpose:** what it does and why it exists
- **Inputs / outputs:** what comes in, what goes out; include types where possible
- **Flow:** short step-by-step explanation of the important path
- **Key invariant or side effect:** hidden constraints, ordering requirements, DB writes, API calls, file writes, sentinels, mutations
- **Called by / calls:** upstream callers and downstream dependencies worth knowing
- **Edge cases:** empty input, duplicate data, retries, partial failures, missing config, pagination, auth/session expiry, etc.
- **Safe modification notes:** what to preserve if changing this function

Skip trivial getters, setters, or obvious one-line wrappers.

---

**5. Execution flow / call graph**

Show the main runtime path through the file.

```text
entry_function()
  -> helper_one()
  -> helper_two()
      -> db_write()
```

Only include meaningful calls, not every tiny helper.

---

**6. Data flow**

Explain how the main data object changes as it moves through the file.

| Stage | Variable / object | Transformation |
|---|---|---|

---

**7. Cross-cutting notes**

Cover patterns that span the whole file:

- Error handling strategy: silent vs raise vs log-and-continue
- Concurrency model: async, locks, thread-safety assumptions
- Global state or module-level singletons
- DB/API/file-system side effects
- Extension points: how to add a subclass, field map, route, collector, parser, etc.
- Known risks, bugs, or code smells
- Performance considerations

---

**8. Testing notes**

Mention:

- Existing test files, if visible
- Functions that need unit tests
- Integration points that need mocks
- High-risk branches
- Regression cases to add

---

### For a single function

If asked about a single function using:

```text
/explain-code path/to/file.py::function_name
```

Skip sections 1–3 and use this structure:

**Context:** `function_name` belongs to `ClassName` / module `file.py`.

**`function_name(params)`**

- **Purpose:** what it does and why it exists
- **Inputs / outputs:** what comes in, what goes out; include types where possible
- **Flow:** short step-by-step explanation
- **Key invariant or side effect:** hidden constraints, ordering requirements, DB writes, API calls, file writes, sentinels, mutations
- **Called by / calls:** upstream callers and downstream dependencies worth knowing
- **Edge cases:** non-obvious failure modes or unusual inputs
- **Safe modification notes:** what to preserve if changing this function
- **Testing notes:** tests or mocks needed for this function

---

## Rules

- Never explain what code does by merely restating the function name.
- Explain **why** the code exists and what is non-obvious.
- Always use `[file.py:line](file.py#Lline)` format when referencing specific lines.
- If line numbers are unavailable, say `line numbers unavailable` once, then continue without fake line links.
- Match depth to complexity:
  - 5-line helper: short explanation
  - 50-line function: structured breakdown
  - 200-line pipeline: full flow, invariants, edge cases, and testing notes
- Do not produce a wall of prose.
- Prefer tables, bullets, and compact call graphs.
- Do not invent callers, tests, or line numbers. If not visible, say `not visible from this file`.

