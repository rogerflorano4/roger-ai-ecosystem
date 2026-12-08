# Product Backlog — ROGER

**Status:** Initial proposed backlog. Priorities are provisional.

| ID | Epic | Work item | Priority | Dependency / note |
|---|---|---|---|---|
| ROG-001 | Foundation | Confirm MVP scope, users and measurable outcomes | P0 | Discovery |
| ROG-002 | Foundation | Confirm repository visibility and content policy | P0 | Security |
| ROG-003 | Architecture | Compare hosting, persistence and authentication options | P0 | Verify quotas/costs |
| ROG-004 | Architecture | Record accepted architecture and data flow | P0 | ROG-003 |
| ROG-005 | Workspace | Create and list projects | P1 | Data model |
| ROG-006 | Workspace | Edit and archive projects | P1 | ROG-005 |
| ROG-007 | Tasks | Create/update tasks and statuses | P1 | Project model |
| ROG-008 | Tasks | Filter tasks by project and status | P1 | ROG-007 |
| ROG-009 | Knowledge | Save and open document references | P2 | Privacy/access model |
| ROG-010 | Research | Capture findings and source URLs | P2 | Project model |
| ROG-011 | Decisions | Record decisions, rationale and status | P2 | Project model |
| ROG-012 | Dashboard | Summarize projects and task status | P2 | Workspace/task data |
| ROG-013 | Quality | Add automated tests for core workflows | P1 | Initial implementation |
| ROG-014 | Delivery | Document local setup and deployment | P1 | Stack decision |
| ROG-015 | Intelligence | Prepare reusable AI research/analysis briefs | P3 | Workspace foundation |
| ROG-016 | Automation | Evaluate n8n and webhook use cases | P3 | Stable API/events |

## Definition of Ready
Clear user outcome, observable acceptance criteria, known dependencies, priority rationale and sufficient technical context.

## Definition of Done
Acceptance criteria demonstrated; code reviewed; relevant tests run; validation/error paths considered; security/privacy reviewed; docs/config updated; local setup reproducible; deployment/rollback understood; limitations disclosed.

Use lightweight Agile/Kanban: prioritize, limit work in progress, set a small weekly goal, demonstrate a working increment and retrospect. Use Scrum only when a genuine team and Sprint cadence exist.
