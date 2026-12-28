---
id: radio-option
name: Radio option
version: 0.1.0
format: 2
lifecycle: backlog
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-28
---

# CRD: Radio option

---

# 1 · Requirements

## Purpose

One choice in a radio group. People use radio options to see every available answer to a question
and pick exactly one.

## Scope

**In scope:**

- One radio option, with a visible or hidden label
- A link inside the label

**Out of scope:**

- The question, the error message and the only-one-selected rule: Radio group
- Choosing any number of options: Checkbox
- A setting that takes effect immediately: Switch

## Anatomy

- **Circle**: the round outline that shows whether the radio option is selected
- **Dot**: the mark inside the circle when selected
- **Label**: the text naming the choice. Can be hidden
- **Link**: consumer content inside the label. Optional

## Functional requirements

* F1: A radio option is either selected or unselected.
* F2: The dot shows only when the radio option is selected.
* F3: Activating an unselected radio option selects it.
* F4: Activating a selected radio option leaves it selected.
* F5: The label can be hidden.
* F6: The label sits after the circle.
* F7: A long label wraps. It never truncates.
* F8: When the label wraps, the circle aligns with its first line.
* F9: The label may contain a link.
* F10: The person can't select a disabled radio option.

## States

* S1: Every state exists for both selected and unselected.
* S2: Default: at rest.
* S3: Hover: the pointer is over the circle, the label or the space between them.
* S4: Pressed: the pointer is held down on the circle, the label or the space between them.
* S5: Focus: the radio option has keyboard focus.
* S6: Disabled (F10).
* S7: In a disabled radio option, the link keeps its enabled appearance.

## Behaviour

* B1: Clicking the circle, the label or the space between them activates the radio option.
* B2: Clicking the link follows it and leaves the selection unchanged.
* B3: The link still works when the radio option is disabled.
* B4: The dot fades in when the radio option is selected and out when it is unselected.
* B5: The circle's colour fades between its selected and unselected treatments.
* B6: Under reduced motion, a selection change jumps straight to the end state.

## Content

## Accessibility

* A1: The dot is decorative and hidden from assistive technology.

## Integration

**Composition rules:**

* I1: A radio option always sits inside a Radio group.

**Children:** none

**Used in:** Radio group

## Ruled out

- A description under the label: extra layout rules, and long lists get heavy.
- An icon beside the label: it competes with the circle.
- An error state: no single option is wrong. The mistake is not answering, so the Radio group
  shows the error.
- A hidden state: nothing shows on the radio option itself. What happens around it is the Radio
  group's job.
- A read-only state: web radios have none built in. Show the answer as text instead.
- Clearing on a second activation: it surprises people and can wipe an answer by accident.
- A second size: web only, and no evidenced need yet.
- Truncating the label: people would choose between options they can't fully read.
- A full-row click target: people could change their answer by clicking empty space.
- Use outside a Radio group: a lone choice could never be undone.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

For the Radio group CRD to settle:

- When an option is hidden: whether the others close the gap, whether that moves, and what
  happens if the hidden option was selected
- How the group shows its error

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-28: Named Radio option: consistent with "option" in related controls, such as dropdown
  lists.
* 2026-12-28: F9: a link puts help where people decide.
* 2026-12-28: B3: the link can explain why the option is unavailable.
* 2026-12-28: F6: the circles line up down a list.
* 2026-12-28: F5: the same radio option works in tables and selectable cards.
* 2026-12-28: S4: shows the click or tap registered, which matters most on touch, where there is
  no hover.
* 2026-12-28: Stays `composition: basic` with a link in the label: the link is consumer content.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- Choosing exactly one answer from a short list, where seeing every option helps

**When not to use:**

- More than one answer can be true: use Checkbox
- A setting that takes effect immediately, with no submit: use Switch
- A long list, past about seven options: use Dropdown list
- Moving between views of a page: use Tabs
- Switching how the same content is shown, such as list or grid: use Segmented button

**Patterns:**

- **Preselecting:** start with nothing selected, unless there's a real current value or a safe,
  genuine default. Never preselect a sensitive or risky choice.
- **Hiding the label:** only where the surroundings name the choice, such as a table row or a
  selectable card. Give it an accessible name that says which one it is.

**Content:**

- Front-loaded and distinct: "Email" and "Post", not "Contact me by email" and "Contact me by
  post". Don't repeat the group label.
- Options never overlap: "18 to 24" and "25 to 34", not "18 to 25" and "25 to 34".
- Offer a way out where it's a valid answer: "None", "Other" or "Prefer not to say".
- Links say where they go: "See express prices", not "Learn more".

## Gotchas

- People can't get back to "no answer" once they've chosen (F4).

---
