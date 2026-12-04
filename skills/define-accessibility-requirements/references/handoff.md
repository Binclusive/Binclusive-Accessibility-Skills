# Developer handoff

Use [WCAG 2.2](https://www.w3.org/TR/WCAG22/) for criteria and levels, [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/) for intent and exceptions, and [ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/) for informative web widget guidance when the interaction is known. Record the target baseline and platform. The checks below prompt applicability review across the complete criteria list.

| Product cue | Investigate |
| --- | --- |
| Navigation, search, filtering and results | Link purpose, headings and programmatic structure, keyboard/focus order, navigation consistency, result changes or empty states, and focus/context after routing. |
| Create, edit, submit or upload | Labels and instructions, format constraints, programmatic input purpose, keyboard and pointer alternatives, textual and associated errors, status announcements, data retention, redundant entry and upload progress. |
| Sign-in, verification, session expiry | Accessible authentication alternatives/support, paste and password manager compatibility, time extension or applicable exceptions, focus and recovery. |
| Payment, consent, deletion and other consequential actions | Applicable confirmation, review or reversal, clear control names, keyboard operation, and reliable feedback. |
| Media, charts and documents | Text alternatives, captioning or audio description where applicable, meaningful structure, accessible access to equivalent data and playback controls. |
| Conditions affecting the entire process | Zoom, reflow, text spacing, color use, contrast, target size, orientation, navigation order, language and accessible completion across steps and states. |

## Task record

Start the file with target project, platform, WCAG baseline, source revisions, included/excluded scope and related project artifact paths. Group tasks under story or flow so they can be handed to developers. Each task has:

- Stable project-scoped ID, short title, status and story/flow.
- Source locator and classification as source-stated, accessibility-derived or dependent on a product decision.
- Screen or step, UI element, states and prerequisites. Add design checklist/component links when available.
- Requirement specifying an observable outcome. Use semantic implementation notes where the platform and interaction support them.
- One or more Given / When / Then checks, with keyboard, assistive technology or visual inspection method as relevant.
- Applicable WCAG success criteria with levels, or a named informative/project practice, and open dependencies.

## Example

- [ ] **REQ-CHECKOUT-EDIT-ADDRESS-ERROR** · Identify an invalid delivery postcode
  - Source: Checkout PRD v3, CHECKOUT-04, “Invalid postcode”. Accessibility-derived from the stated input and validation. Component pointer pending design.
  - Requirement: Identify the postcode field and describe its error in text associated with the field. Provide a correction suggestion when one is known and appropriate.
  - Acceptance: Given an invalid postcode, when a user submits the step, then the postcode error explains the issue in text. When the user navigates to the input with a screen reader on the target platform, the input name and associated error are available.
  - Basis: WCAG 2.2 SC 1.3.1 and 3.3.1 (A), 3.3.3 (AA).
  - Open decision: Supported postcode formats by delivery country. Resolve before finalizing the correction hint.
