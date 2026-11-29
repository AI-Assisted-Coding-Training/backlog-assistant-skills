# Backlog Assistant

Domain vocabulary for preparing, breaking down, and refining a product backlog in GitHub Issues and Projects.

## Language

**Ticket**:
An Epic or a Story tracked in the backlog and identified by its native GitHub issue number (`#N`). Bugs are out of scope.
_Avoid_: Work item, task, bug, synthetic key (e.g. `PPO-4`)

**Epic**:
A business-oriented Ticket representing a coherent body of work too large for a single Story, tracked in the Shared Project with `IssueType` set to `Epic`.
_Avoid_: Feature, initiative, theme

**Story**:
A user-facing Ticket delivering a vertical, testable increment of value, linked as a native sub-issue of its parent Epic and tracked in the Shared Project with `IssueType` set to `Story`.
_Avoid_: Task, sub-task, ticket (when specifically meaning a Story)

**Spike**:
A time-boxed research or investigation Story that produces knowledge rather than a user-facing behaviour change, with a title prefixed by `[Spike] `.
_Avoid_: Investigation task, research ticket, `[SPIKE]`

**Draft Story**:
A Story created during Epic Breakdown that contains only its title and value statement (and optional `Blocked by` references), waiting to be refined. This is a content state only — no GitHub `draft` label is used.
_Avoid_: Outline story, unrefined story, stub, GitHub draft issue

**Refined Story**:
A Story whose full template sections (Introduction, Acceptance Criteria, Technical Notes, Testing Notes, and optional Out of Scope) have been completed and agreed with the team.
_Avoid_: Ready story, finished story

**Shared Project**:
The GitHub Project v2 board shared across teams where all Epics and Stories are visible together.
_Avoid_: Board, sprint board, team project

**Team Repository**:
An individual team's GitHub repository where its Issues live and where `.backlog/config.json` is stored.
_Avoid_: Project repo, workspace
