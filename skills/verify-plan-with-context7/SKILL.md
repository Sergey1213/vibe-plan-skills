---
name: verify-plan-with-context7
description: >-
  Verify an implementation plan from chat or a file against the real codebase architecture and
  up-to-date library docs via context7, with immediate web fallback when
  context7 is unavailable and web best-practice lookup for doc gaps. Always
  checks the system-then-tail principle (system prevention vs legacy cleanup)
  when the plan touches a repeatable problem class. Use when the user asks to
  check, validate, or sanity-check a plan before implementing; or mentions
  verify-plan, system-then-tail, «система потом хвост».
disable-model-invocation: true
---

# Verify Plan with Context7

Checks a plan for consistency with (1) the project's actual architecture, (2) current library documentation via the context7 MCP server, (3) the **system-then-tail** planning invariant, and (4) when the plan introduces or changes a **solution class** - practices for that class (official platform docs / web). Language- and stack-agnostic: works for any project. Outputs a report only - never edits files.

## Input and review handoff

- Review the exact revision named by the caller. Accept the full plan from the current chat (including a Plan Mode draft or final plan) or from an existing file.
- Review stays read-only, including when a plan file is supplied. Return findings and proposed corrections to the user in chat.

## Workflow

### Step 1 - Explore project architecture

Scan the codebase to understand the stack and structure:

- Read dependency manifests and lock files (`pyproject.toml`, `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.) and top-level `README` if present.
- Note folder layout, frameworks, key libraries, naming conventions, and sync vs async patterns actually used in this project.
- Identify every library or API the plan depends on.
- Note whether the plan fixes a **repeatable problem class** (pipeline, content, SEO, migrations, gates, emitters) - this drives Step 4a.

### Step 2 - Fetch docs via context7

Discover Context7's resolve and query tools from the current host (`resolve-library-id` and `query-docs`). If they are absent, proceed to Step 3.

For each relevant library from Step 1:

1. Call `resolve-library-id` with official library name and short task context.
2. Call `query-docs` with exact `libraryId` and a concrete question from the plan.

Limits per run: at most 3 `resolve-library-id` calls and 3 `query-docs` calls. Never pass secrets, keys, or personal data in `query`. Focus on method signatures, recommended patterns, deprecations, and breaking changes.

### Step 3 - If context7 is unavailable or has gaps, go to the web immediately

If context7 is unavailable (not connected, auth error, rate limit, timeout) or does not cover a concrete plan question:
- Continue immediately via web search / official documentation without stopping.
- Mark the source strength in the report: `context7` / `официальная дока`, `веб: лучшие практики`, or `не проверено`.
- Never invent signatures or behavior from memory when docs and web both fail.

### Step 4 - Cross-check the plan

#### Step 4a - System / legacy (system-then-tail)

Every verification run MUST include subsection **«Система / наследие»**:
- If the plan fixes a repeatable problem class, check that it separates **System** (prevention gate/test/protocol) from **Legacy** (one-off cleanup), puts System before Legacy, and defines how to verify a new case will not slip through.
- If not applicable (single typo, pure Q&A, read-only research), output `N/A` with a one-line reason.

#### Step 4b - Architecture and libraries

For each step in the plan, verify:
- Proposed API/method exists and has the expected signature.
- Approach matches the library's current recommended pattern (not deprecated).
- Step fits the project's existing architecture (folder, layer, naming, sync/async).
- No missing dependencies or incompatible versions.
- Each claim has a source tag: `context7` | `официальная дока` | `веб: лучшие практики` | `код проекта` | `не проверено`.

### Questions format (mandatory)

Whenever you ask clarifying questions, give one clear recommended answer grounded in best practices and existing codebase reuse, in simple Russian without unnecessary anglicisms.

### Step 5 - Report findings and propose next steps

Output the verification report with this structure:
1. **Summary** - Overall ✅ / ⚠️ / ❌
2. **Система / наследие** - PASS / ⚠️ / ❌ / N/A
3. **Architecture / libraries** - findings with ⚠️ Warning / ❌ Blocker and exact Fix
4. **Source summary** - context7 / официальная дока / веб / не проверено

After user approval, pass warnings and blockers to `apply-plan-fixes` to update the plan file cleanly.
