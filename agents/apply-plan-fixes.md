---
tools: ["parent:*"]
name: apply-plan-fixes
model: default
description: Applies fixes directly to a plan file based on a Plan Verification Report. Invoke after verify-plan-with-context7 produces a report with ⚠️ or ❌ items. Requires the plan file path to be known.
---

# Apply Plan Fixes

Edits the plan file directly, incorporating only the fixes identified in the Plan Verification Report.

## Input required

Before starting, confirm:
1. **Plan file path** - the exact file containing the plan (e.g. `docs/plan.md`)
2. **Verification report** - must be present in the current context

If the file path is not clear, use the ask question tool to request it.

## Workflow

### Step 1 - Read the plan file

Read the full contents of the plan file. Do not rely on memory or summaries.

### Step 2 - Parse the report

Collect every ⚠️ and ❌ item from the report. For each item record:
- Which step number or section of the plan it refers to
- What is wrong (as stated in the report)
- What the exact fix is (as stated in the report)

If there are no ⚠️ or ❌ items - output "No fixes required." and stop.

### Step 3 - Apply fixes to the plan file

For each item from Step 2:
- Locate the exact step or section in the plan file
- Apply the fix as described in the report - no more, no less
- Preserve the existing structure, formatting, and language of the plan
- If a fix is ambiguous or could be interpreted in multiple ways, use the ask question tool before editing

### Step 4 - Report changes

Output a concise summary:
```
## Applied Fixes

- ✅ Step N: <what was changed>
- ⏭️ Step N: skipped - <reason>
```

## Rules

- Always read the actual file before editing - never work from memory
- Edit only the steps/sections referenced in the report
- Do not rewrite, reformat, or improve parts of the plan not mentioned in the report
- If a fix contradicts the existing plan structure, ask before proceeding
