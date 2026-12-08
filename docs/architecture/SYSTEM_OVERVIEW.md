# ROGER System Overview

**Status:** Conceptual; not an implemented architecture | **Version:** 0.1.0

## Context
ROGER is intended to coordinate project information, software development, automation and AI-assisted research. The first product concept is the Roger Command Center.

## Logical capabilities
- **Roger Intelligence:** prepares briefs, gathers independent model perspectives, compares claims and synthesizes results.
- **Roger Development:** application design, code, testing and delivery.
- **Roger Automation:** integrations through APIs, webhooks and workflow tools.
- **Roger Projects:** project records, documents, tasks, research and decisions.

These are logical boundaries, not separate deployed services. Prefer a simple modular application unless requirements justify more complexity.

## Candidate components
| Concern | Candidate | Status |
|---|---|---|
| Interface | Browser application | Proposed |
| Application logic | To be selected | Open |
| Structured data | Google Sheets or alternative datastore | Open |
| Documents | User's Google Drive | Intended; access not verified here |
| Source control | GitHub repository | Repository exists |
| Automation | n8n in a later phase | Proposed |
| AI providers | ChatGPT, Claude, Perplexity consumer tools | Guided workflow first; API billing is separate |

## Conceptual flow
1. User creates or opens a project.
2. Application reads/writes project records through the selected persistence layer.
3. User saves references to private Drive documents without copying their contents into this public repository.
4. User prepares a research or analysis brief.
5. External AI tools may be used manually at first; results and sources are captured back into the workspace.
6. User reviews and approves consequential decisions.

## Trust boundaries
Validate client input; minimize Google OAuth scopes; treat external AI outputs and documents as untrusted; keep credentials out of Git; never store private Drive links or personal data in this public repository.

## Architecture status
No production architecture has been accepted. Hosting, persistence, authentication, deployment and AI integration remain open decisions. Record accepted decisions under architecture/decisions/.
