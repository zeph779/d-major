---
id: radio-option
name: Radio option
version: 0.3.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/zLT16u2YmL2WRPxXUyz8Pz/?node-id=2013-103
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-29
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
* F11: Selecting another radio option in the group unselects this one, even when it is disabled.
* F12: Hiding the label also hides its link.

## States

* S1: Every state exists for both selected and unselected.
* S2: Default: at rest.
* S3: Hover: the pointer is over the circle, the label or the space between them, except on the
  link. Never when disabled.
* S4: Pressed: the pointer is held down on the circle, the label or the space between them, except
  on the link. Never when disabled.
* S5: Focus: the radio option has keyboard focus.
* S6: Disabled (F10).
* S7: In a disabled radio option, the link takes the disabled label's colour and keeps its
  underline.

## Behaviour

* B1: Clicking the circle, the label or the space between them, except on the link, activates an
  enabled radio option.
* B2: Clicking the link follows it and leaves the selection unchanged.
* B3: The link still works when the radio option is disabled.
* B4: The link is its own Tab stop, except when hidden (F12).
* B5: Arrow keys move between radio options and skip links.
* B6: The dot fades in when the radio option is selected and out when it is unselected.
* B7: The circle's colour fades between its selected and unselected treatments.
* B8: Under reduced motion, a selection change jumps straight to the end state.

## Content

## Accessibility

* A1: The dot is decorative and hidden from assistive technology.
* A2: The radio option's accessible name is the whole label, including the link's text.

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
- How a text field appears below a selected option, such as "Other"

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | unselected | unselected, selected | |
| state | Variant | default | default, hover, pressed, focus, disabled | Only disabled is a code prop; the rest are interaction states |
| Show label | Boolean | true | | |
| Label | Text | Radio option label | | A link has no property: type it into the label |

## Design decisions

* 2026-12-28: Named Radio option: consistent with "option" in related controls, such as dropdown
  lists.
* 2026-12-28: F9: a link puts help where people decide.
* 2026-12-28: B3: the link can explain why the option is unavailable.
* 2026-12-28: S7: the underline still signals a link, while the colour de-emphasises it.
* 2026-12-28: F6: the circles line up down a list.
* 2026-12-28: F5: the same radio option works in tables and selectable cards.
* 2026-12-28: F11: nobody gets stuck with an unavailable answer. To lock an answer, disable the
  whole group.
* 2026-12-28: A2: arrow keys skip links (B5), so the name is how people learn there is one.
* 2026-12-28: S4: shows the click or tap registered, which matters most on touch, where there is
  no hover.
* 2026-12-28: The selected circle is filled, with a light dot: it matches Checkbox and the shared
  control colours already cover it.
* 2026-12-28: The dot is slightly larger than the concept's, so it needs no new token.
* 2026-12-28: Stays `composition: basic` with a link in the label: the link is consumer content.
* 2026-12-29: F12: labels with and without links follow the same rule, and B4 keeps keyboard users
  from landing on a link nobody can see.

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

- **Preselecting:** start with nothing selected, because a preselected answer is easy to submit
  without noticing. Two exceptions: show the real answer if there already is one, or start with a
  default that suits most people and is harmless if missed. Never preselect health, money or consent
  answers, or the option that costs more.
- **Hiding the label:** only in table rows and selectable cards, where the surroundings name the
  choice. The accessible name says which one it is. If people need the link, put it in the row or
  card (F12).
- **Ordering:** use a natural order if there is one, such as size, date or price. Otherwise, put the
  most common answer first. "Other" and "Prefer not to say" always go last.
- **Explaining "Other":** when people need to explain, show a labelled text field below the option
  once it's selected.
- **Unavailable options:** disable an option when people would expect to see it or could make it
  available, and say why, for example with a link in the label (B3). Leave it out if it can never
  apply to them.

**Content:**

- Front-loaded and distinct: "Email" and "Post", not "Contact me by email" and "Contact me by
  post". Don't repeat the group label.
- Options never overlap: "18 to 24" and "25 to 34", not "18 to 25" and "25 to 34".
- Offer a way out where it's a valid answer: "None", "Other" or "Prefer not to say". People can't
  get back to "no answer" once they've chosen (F4).
- Links are short and say where they go: "See express prices", not "Learn more". Screen readers
  read them as part of the option (A2).

## Gotchas

- After a disabled option is unselected, people can't return to it (F10, F11).

---
