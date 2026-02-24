This page outlines the key states used across the Adapt framework and the visual indicators that communicate them to learners. It serves as a conceptual reference for framework and plugin developers.

Based on [#3557](https://github.com/adaptlearning/adapt_framework/issues/3557). Contributions welcome — see the issue's TODO list for areas that need examples, references, and accessibility guidance.

## Priority

'Priority' describes whether content is optional or required. It applies to menus, pages, articles, blocks and components.

| Name | Description |
| --- | --- |
| Optional | Content does not need to be completed to mark the parent or tracking criteria complete. |
| Required | Content needs to be completed to mark the parent or tracking criteria complete. |

The key model attribute is [`_isOptional`](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**Current indicators:**

- PageLevelProgress "Optional Content" text
- [Priority labels](https://github.com/adaptlearning/adapt_framework/wiki/Priority-labels) (configurable per content type)

**Related work:**

- [Add text labels to boxMenu](https://github.com/adaptlearning/adapt-contrib-boxMenu/pull/193)
- [Added accessibility text to schemas](https://github.com/adaptlearning/adapt-contrib-core/pull/521)

## Locked

Items which should not yet be accessed or which have criteria to unlock them can be considered 'locked'.

| Name | Description |
| --- | --- |
| Locked | The criteria have not been met to view this content. |
| Unlocked | Pseudo status with no existing meaning. |

The key model attribute is [`_isLocked`](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes), controlled via `_lockType`. See [Locking objects with '_isLocked' and '_lockType'](https://github.com/adaptlearning/adapt_framework/wiki/Locking-objects-with-'_isLocked'-and-'_lockType') for configuration details.

**Current indicators:**

A locked icon and/or a disabled state is used to signify that something is locked:

- Trickle buttons
- PageLevelProgress items
- Menu items

**Related work:**

- [Lock icons implementation](https://github.com/adaptlearning/adapt-contrib-vanilla/issues/446#issuecomment-1991480958)

## Visited

'Visited' is typically used to show that some of a page's children have been interacted with or that a component item has been selected.

Page visited has two potential modes:

1. The page was opened in this session
2. The page was restored and some of its descendants were completed or visited

**Current indicators:**

- Menu progress bars showing more than the minimum notch
- Component items showing highlighted and/or ticked where supported

**Related work:**

- [Add progressive indicators for narrative, hotgraphic, accordion](https://github.com/adaptlearning/adapt-contrib-pageLevelProgress/pull/221)

## Selection

'Selection' signifies that a user has chosen a subset of options from a visible list. It is the common term for the `_isActive` status of the `ComponentItemModel` and `ItemModel` code.

| Name | Description |
| --- | --- |
| Selected | The user has chosen this item. |
| Not Selected | The user has not chosen this item. |

**Current indicators:**

- MCQ radio and checkboxes, either unfilled or filled
- GMCQ highlighting
- Hotgraphic pagination
- Accordion highlighting / expansion
- Narrative indicator highlighting
- Matching highlighting / dropdown
- Slider handle
- Text input cursor

## Completion

'Completion' usually denotes that a component, item or page has been interacted with in totality.

Completion is subject to the 'priority' of its children (blocks to articles, items to components, etc) and the rules governing their completion, such as inview states, item visited states, [`_requireCompletionOf`](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes), correctness criteria, branching ends etc.

Completion can also refer to the fulfillment of the course tracking criteria — a course is said to be complete at its conclusion.

Completion applies to menus, pages, articles, blocks and components. For presentation component items, completion is usually called `_isVisited`.

| Name | Description |
| --- | --- |
| Complete | The content has been fully interacted with. |
| Incomplete | The content has not yet been fully interacted with. |

The key model attributes are [`_isComplete` and `_isInteractionComplete`](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**Current indicators:**

- PageLevelProgress bars — unfilled, partly filled or filled — on menu items, the navigation bar, drawer items and title asides
- Question buttons marking central icon with a tick or cross
- Question buttons disablement
- Question interface disablement
- Menu ticks
- Item visited ticks in Hotgraphic, Accordion, Media and Narrative
- Item visited highlighting in Accordion, Narrative

## Correctness

'Correctness' is a sub-state of 'complete', such that something generally can't be wholly marked for correctness whilst being incomplete.

Correctness tends to apply to question components, question component items and assessments.

### Component / item level

| Name | Current indicator |
| --- | --- |
| Correct | Tick and/or feedback |
| Partly correct | Cross and/or feedback |
| Incorrect | Cross and/or feedback |

**Current indicators:**

- Tutor for notify or inline feedback
- Question buttons ticks and crosses
- MCQ, GMCQ, Matching item ticks and crosses

### Assessment level

Assessment correctness tends to have more complex criteria than item and question correctness, such as score or the number of items correct thresholds.

| Name | Description |
| --- | --- |
| Pass | The specified criteria have been met. |
| Fail | The specified criteria have not been met. |

**Correctness feedback includes:**

- Assessment results
- LMS completion/pass/fail status

## Accessibility

*This section is a placeholder.* Standard accessibility practices for conveying these states to screen readers need to be documented. Contributions welcome — see [#3557](https://github.com/adaptlearning/adapt_framework/issues/3557).

Areas to cover:

- ARIA roles and properties for each state (e.g., `aria-disabled` for locked, `aria-selected` for selection)
- `aria-live` regions for dynamic state changes
- Screen reader announcements for completion and correctness feedback
- Existing `ariaLabel` patterns used across core plugins
