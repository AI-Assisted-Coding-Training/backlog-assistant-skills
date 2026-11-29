# Epic Breakdown Workflow

Slice an Epic into vertical, INVEST-compliant **Draft Stories** and create them in GitHub linked as native sub-issues of the Epic.

Read `references/breakdown-patterns.md`, `references/templates.md`, and `references/github-cli.md`.

**Absolutely NEVER implement code changes.**

---

## Step 1 — Load the Epic and Existing Stories

1. Ensure you have the Epic's GitHub issue number (`#N`). If not provided, ask the user.
2. Fetch the Epic and all of its existing linked sub-issue Stories from GitHub (read-only, no `approve` needed) and save them inside `.backlog/`.
3. Treat any already-existing Stories as read-only context so you do not duplicate them.

---

## Step 2 — Check INVEST & Interview the User

1. Check whether the Epic satisfies INVEST (minus Small). If the Epic lacks a clear persona or user value (e.g. a technical task pretending to be an Epic), surface the gap and resolve it with the user before slicing.
2. Identify the splitting pattern(s) from `references/breakdown-patterns.md` that fit best.
3. Interview the user **one question at a time** using this exact format (marking the recommended choice with `[RECOMMENDED]`). Skip anything already answered in the Epic or user context:

```markdown
**Q1 - <Clear question?>**

- A: <Option A> [RECOMMENDED]
- B: <Option B>
- C: <Option C>
```
4. Probe:
   - Dominant splitting pattern (propose the best fit with a one-line rationale)
   - Unknowns surfaced by the pattern (workflow middle steps, CRUD operations behind "manage/support", rule variations, non-functional thresholds)
   - Whether a `[Spike]` Story is needed up front for an implementation unknown

Never invent personas, thresholds, third-party choices, or deadlines.

---

## Step 3 — Propose the Story Breakdown

Present the proposed list of **Draft Stories** in recommended creation/delivery order (most independent / prerequisite slices first). For each Story, show:

- **Title** (≤ 7–8 words, starts with an action verb, or `[Spike] ` for spikes)
- **Value statement** (`**As the** {{PROJECT_NAME}} ... / **I want** ... / **So that** ...`)
- **Blocked by**: which other Stories (existing `#N` or earlier proposed Stories) must complete first, if any

Ask the user:
- Does the granularity feel right (too coarse or too fine)?
- Are the dependencies accurate?
- Should any Stories be merged, split, or removed?

Iterate until the user agrees with the list.

---

## Step 4 — Save Local Files, Approval Gate & Batch Create in GitHub

1. Save each proposed Draft Story as a Markdown file inside the discovered `.backlog/` folder using the **Draft Story Template** in `references/templates.md` (value statement only + `## Dependencies` if blocked — do **not** fill in Acceptance Criteria, Technical Notes, or Testing Notes yet; those happen during Story Refinement).
2. Present the complete list of Draft Stories (titles, value statements, dependencies) and a **plain-English explanation** of what will happen in GitHub:
   - "I will create **X** new Story issues in `<owner/repo>`, add each to Shared Project `#<projectNumber>` (`<projectTitle>`) with IssueType **Story**, and link each as a sub-issue under Epic `#<EPIC_N>`."
3. **Do NOT show raw `gh` CLI commands in chat.**
4. Ask: **"If everything looks good, please type `approve` so I can create these stories in GitHub."**

**Hard stop.** Wait until the user explicitly types `approve` (one batch approval covers all Draft Stories in the breakdown).

Once approved:
- Create the Stories sequentially in dependency order using `references/github-cli.md`, substituting real `#N` numbers into any `Blocked by #<N>` lines as prerequisites are created.
- Add each Story to the Shared Project with `IssueType = Story` and link it as a native sub-issue of the Epic.
- Update the local Markdown filenames with their assigned `#N`.
- Report a concise table of created Stories (`#N`, title, GitHub URL) and suggest refining them one by one next.
