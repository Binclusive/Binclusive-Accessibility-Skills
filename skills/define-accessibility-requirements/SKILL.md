---
name: define-accessibility-requirements
description: Extract UI accessibility requirements from PRDs, business requirements documents, user stories, and acceptance criteria for product managers and business analysts. Save developer-ready tasks in the project Binclusive workspace. For reviewing visual designs use review-design-accessibility.
metadata:
  display_name: "Define Accessibility Requirements"
  short_description: "Turn product requirements into accessibility tasks"
---

# Define Accessibility Requirements

Turn the UI implied by the supplied product documents into traceable implementation requirements. Use WCAG 2.2 AA (A and AA) as the default web baseline, or the user-specified standard and level. For native platforms use the relevant platform semantics and [WCAG2ICT](https://www.w3.org/TR/wcag2ict/) as applicable. Read the [handoff guide](references/handoff.md) before drafting.

1. Confirm source, revision and target project from the request and available context. Use the connected document tool for an authorized link when available, or read the supplied file/text. Record accessible sections and gaps. Read any relevant existing project map, `projectdesign.md`, design checklist and business handoff in the project. When both skills run in the same request, use the current design review as a source even before its checklist is saved. Work from the available source and mark open scope when a source is missing.
2. Walk each user story and process step. Identify explicit and implied UI for each actor and state, including alternate and error paths, permissions, validation, waits, status changes, and completion. Trace each element/flow to its source section, story ID or paragraph. Tag source requirements, accessibility requirements derived from the source, and product decisions still needed. Preserve the source's business rules.
3. Evaluate applicable WCAG criteria at the combined element, screen and complete-process levels. Produce a checkbox task with a stable ID, testable acceptance criteria, platform, source evidence and reference to relevant WCAG criteria or informative guidance. Keep unknown wording, platform, interaction, or business logic as an open question with its impact. Link overlapping design items by ID and surface conflicts for resolution. Avoid treating proposed controls or states as confirmed design details.
4. Write or update `<project-root>/Binclusive-auditing/accessibility-requirements.md` or the user's explicit project path. Reuse the onboarding directory if available, create it if needed, and proceed without onboarding. With no local project or explicit destination, deliver the Markdown inline. Preserve verified status and unaffected or user-edited records. Update changed items by stable ID and flag stale acceptance evidence if the requirement changes. Use the language of the requested handoff or the source document when unspecified.
5. Return the handoff path, covered source scope and open questions affecting implementation. External delivery requires a requested destination and authorization. Keep this handoff separate from implementation audit findings and leave source documents as provided unless editing was requested.
