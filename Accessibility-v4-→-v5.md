# What has changed?
The development of Adapt v5 has continued focus on ensuring both the framework and core suite of Adapt plugins meet the WCAG criteria. Whilst some of the development has been addressing failed criteria, accessibility in Adapt is constantly being improved with the intention to further align with the WCAG. This is largely due to learners, clients, external auditors and accessibility specialists providing valuable feedback on courses authored in Adapt.

Aside from the built-in behaviours covered below, there's been a multitude of plugin updates. From enhanced ARIA, to setting default accessible labels and configurations to provide the most accessible experience. Reducing the setup and knowledge required of the content author.

References: https://www.w3.org/TR/WCAG22/ and https://www.w3.org/WAI/ARIA/apg/patterns/ 

***

# New built-in behaviours

## Scalability
### Adopted relative unit measurement (rem) instead of fixed (px)
Rem units allow for dynamic scaling based on a single root font size and adjust proportionally. Giving greater flexibility over pixels. This is particularly beneficial for users who adjust their browser settings for larger text, as these units scale according to user-defined preferences.

**Reference:** [WCAG 2.2 SC 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)

***

## Headings
### Automated heading levels
Aria levels are calculated dynamically, based upon the existence of a title on the defined parent and the offset through the tree. For example, if a component has no article or block title, its aria level will be calculated relative to the page heading level 1, this is as the block and article offsets are not applied.

[`a11y.ariaLevel`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L187) calculates the `aria-level` of a heading. Default levels come from _config.json:_`_accessibility._ariaLevels` attribute names. These are: "menu", "menuGroup", "menuItem", "page", "article", "block", "component", "componentItem" and "notify".

See: [Automated aria levels](https://github.com/adaptlearning/adapt-contrib-core/pull/146)

**Reference:** [WCAG Headings](https://www.w3.org/WAI/tutorials/page-structure/headings/)

***

## Navigation
### Navigation button order

Button order was introduced to ensure the DOM order matches the visual order of the navigation bar. This also gives flexibility in the visual display of the navigation bar. The sorting order can be configured per course.

See: [Navigation sorting order](https://github.com/adaptlearning/adapt_framework/wiki/Navigation#navigation-sorting-order) on the wiki

**Reference:** [WCAG C27: Making the DOM order match the visual order](https://www.w3.org/TR/WCAG20-TECHS/C27.html)


### Navigation button labels
As part of the [navigation button API](https://github.com/adaptlearning/adapt-contrib-core/pull/339), button labels were introduced to provide a text label based upon the button `aria-label`. Icons are a helpful tool to improve perception, but they aren't a replacement for text. Adding a visible text label makes the button’s purpose obvious.

See: [Navigation Button API](https://github.com/adaptlearning/adapt_framework/wiki/Navigation#navigation-button-api) on the wiki


### Skip to main content
Added the ability to skip to menu or page main content bypassing the navigation bar. Focus is directed to the main content with the first focusable element typically being the menu or page title.

**Reference:** [WCAG G1: Adding a link at the top of each page that goes directly to the main content area](https://www.w3.org/TR/WCAG20-TECHS/G1.html)

***

## ARIA question field introduced across question components
When focusing on a question group or radiogroup, reading the component `displayTitle`, `body` & `instruction` in reference to the question options is too verbose. The `ariaQuestion` field provides the option to specify a succinct `aria-label` for the question with the original `aria-labelledby` as a fallback.

See: [Adds ariaQuestion field to JSON default settings](https://github.com/adaptlearning/adapt_framework/pull/3354)

***

## Allow question answer buttons to be keyboard and screen reader accessible

Used by _ButtonsView_ to retrieve question-specific user answer / correct answer text when question `_canShowModelAnswer` is enabled. When the learner selects the 'show correct answer' / 'hide correct answer' button, a 'live region' gets updated containing the user answer / correct answer `aria-label` text. Prior to this, the button was inaccessible but still enabled for visual users with question-specific user answer / correct answer provided by marking only (ticks and crosses displayed on answer options). 

See: [Allow correct answer/hide correct answer buttons to be keyboard/screen reader accessible](https://github.com/adaptlearning/adapt_framework/pull/3051)

***

## Support user preference for motion
Some users experience distraction or nausea from animated content. For example, if scrolling a page causes elements to move such as content transitioning into the page. When [_isPrefersReducedMotionEnabled](https://github.com/adaptlearning/adapt_framework/blob/70ac425b150177a9cd2516c9a9d7d60f816a4bcc/src/course/config.json#L28C8-L28C38) is enabled and _prefers-reduced-motion_ is set in the browser (user preference) an `is-prefers-reduced-motion` class is appended to the html tag.

See: [Animations in theme should use reduced motion media queries](https://github.com/adaptlearning/adapt-contrib-vanilla/issues/386)

**Reference:** [WCAG C39: Using the CSS reduce-motion query to prevent motion](https://www.w3.org/WAI/WCAG22/Techniques/css/C39.html)

***

## Support for semantic quotes
It's important to ensure that the HTML used in Adapt is semantically correct to ensure the content is accessible to as many users as possible. Representing quotes with CSS styling alone is not identified by assistive tech. The text will read as any other body text on the page regardless how different the visual styling is. Adapt styling for `<blockquote>` and `<q>` was introduced to Vanilla and a brief explanation of some common HTML elements has been detailed on the [wiki](https://github.com/adaptlearning/adapt-contrib-vanilla/wiki/Semantic-HTML#semantic-html).

See: [Making quotes semantic to encourage inclusive design](https://github.com/adaptlearning/adapt-contrib-vanilla/issues/351), [Semantic HTML Quotation](https://github.com/adaptlearning/adapt-contrib-vanilla/wiki/Semantic-HTML#quotation) on the wiki

**Reference:** [WCAG H49: Using semantic markup to mark emphasized or special text](https://www.w3.org/TR/WCAG20-TECHS/H49.html)

***

## Error message when no input provided for question
For question components, the submit button is now disabled until the learner makes a selection. 
Note: If you prefer the old behaviour, you can use the [instructionError plugin](https://github.com/adaptlearning/adapt-contrib-instructionError) to restore it and display an error reiterating the question instructions on an invalid submission.

See: [Error message when no input provided for question](https://github.com/adaptlearning/adapt_framework/issues/2812)


# Updated and improved built-in behaviours
## Invisible labels
The `aria-label` and `aria-labbelledby` attributes only work on [interactive, focusable content](https://developer.mozilla.org/en-US/docs/Web/HTML/Content_categories#interactive_content). Instead, the [`.aria-label`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/less/core/accessibility.less#L9-L25) class is used on span elements to create invisible labels, available to screen readers only.

`<span class='aria-label'>label text<span>`

Including html markup in labels can cause some unexpected reading. Often the screen reader will read the html markup as content announcing each character. To prevent this, [`a11y.normalize`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L799-L810) is used to convert html to text. This remove all html encoded characters, such as `&apos;`.

***

## Heading attribute helper
The heading attribute helper `{{a11y_attrs_heading}}` was deprecated in favour of `{{a11y_aria_level}}` as it's clearer for the handlebars. The helper produces the `role` and default heading level attribute for an element. The default heading level is taken from the map in _config.json_: `_accessibility._ariaLevels`. An absolute value would be "1" or "2" etc. A relative increment would be "@page+1" or "@block+1" (as per [Automated heading levels](https://github.com/adaptlearning/adapt_framework/wiki/Accessibility-v4-%E2%86%92-v5/_edit#automated-heading-levels) above). They are calculated from ancestor values, respecting both `_ariaLevel` overrides and not incrementing for missing `displayTitle` values.

See: [heading.hbs example](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/templates/heading.hbs#L3C79-L3C119)

***

## Heading completion settings
- model: `_disableAccessibilityState` replaced by `_isA11yCompletionDescriptionEnabled`.
- model: `_isA11yCompletionDescriptionEnabled: true` Will cause each HeadingView to render the completion description that describes the state of the content part (menu item, component, etc) to assistive tech.

See: [Add _isA11yCompletionDescriptionEnabled to schema and remove legacy _disableAccessibilityState](https://github.com/adaptlearning/adapt-contrib-core/pull/460)

***
## Focus control
### Readability, focus and seeking forward
The Adapt Framework has two functions to aid in the allocation of focus, both of which seek forward in the document and assess the readability of elements as they go.

[`a11y.focusFirst($element)`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L725) Assigns focus to either the specified element if it is readable or the next readable element. This replaces the deprecated `$("selector").focusOrNext()`.

[`a11y.focusNext($element)`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L709) Assigns focus to the first readable element after the specified element. This replaces the deprecated `$("selector").focusNext()`.

Adapt will automatically focus next if the active element triggers a [blur](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y/browserFocus.js#L35) event due to becoming visibility hidden, display none or becoming disabled using the disabled attributes. This is controlled via _config.json:_`_accessibility._options._isFocusNextOnDisabled`.

[Force focus](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y/browserFocus.js#L87-L93) for screen readers when <kbd>space</kbd> or <kbd>enter</kbd> keys pressed. Screen readers can send a click event without causing focus to happen in some circumstances. This is controlled via _config.json:_`_accessibility._options._isFocusOnClickEnabled` and is enabled by default.

Add a small [delay](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y/browserFocus.js#L95-L100) to each click to allow screen readers to process focus. This is controlled mostly by _config.json:_`_accessibility._options._isFocusOnClickEnabled` and is disabled by default.

These behaviours allow us to more loosely move the screen reader cursor and focus, relying on Adapt Framework to handle the correct allocation for us. See _a11y.js_ for further `_accessibility._options` [defaults](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L22-L38).

### Visible focus
Rather than relying on [keyboard detection](https://github.com/adaptlearning/adapt-contrib-core/blob/master/js/a11y/keyboardFocusOutline.js), `:focus-visible` is used instead. The `:focus` pseudo-class always matches the currently-focused element and displays a visible focus ring, which some consider obtrusive. The `:focus-visible` pseudo-class only matches the focused element if the user needs to be informed where the focus currently is. The `:focus-visible` pseudo-class respects user agents' selective focus indication behaviour while still allowing focus indicator customisation.

See: [MDN :focus vs :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible#focus_vs_focus-visible), [Updated focus to focus-visible](https://github.com/adaptlearning/adapt-contrib-core/pull/274)

### Self-disabling buttons
The Adapt Framework occasionally makes use of functionality we call a 'self-disabling button'. The Submit button used in question components is a good example of this.

Using `aria-disabled` improves discoverability as buttons will not be removed from the focus order of the page. Instead, it signals to assistive tech that a button is disabled whilst reading any associated label, for example “Submit button, unavailable”.
Disabled buttons using the disabled attribute are typically ignored by assistive tech meaning a user won't be aware a button exists until it becomes available whilst the button is visually available to a sighted user.

Note, Adapt automatically cancels click events on `aria-disabled` elements but developers will need to change the appearance of elements so sighted users know they are disabled. This should be done via the `.is-disabled` class.

See: [Switch from disabled to aria-disabled for ButtonsView](https://github.com/adaptlearning/adapt-contrib-core/commit/31baa81d5b737e238f864ce6fc737faa686a8cfc#diff-e7703483d79b6df92241b9b485f4577530ecdfb9b3df40b02a10a97ea6b13150)

**Reference:** https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-disabled, https://css-tricks.com/making-disabled-buttons-more-inclusive/

***

## Popups
With browsers and screen readers there are two ways of navigating to content under a modal popup: via tabbing and via the screen reader cursor.

### Content restrictions
To prevent users from accessing content outside of the modal popups, Adapt Framework can restrict both the tabbing and screen reader cursor, isolating the user to just the popup content.

[`a11y.popupOpened($element)`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L876) restricts the tabbing and screen reader access to just the element provided. This replaces the deprecated `Adapt.trigger("popup:opened", $popupElement)`.

[`a11y.popupClosed($target)`](https://github.com/adaptlearning/adapt-contrib-core/blob/89a0421ba06e127bfb0b5825a2bd7e839e06d49b/js/a11y.js#L887) reverts the tabbing and screen reader access and moves the focus to the element provided. This replaces the deprecated `Adapt.trigger("popup:closed", $focusTarget)`.

### Tab wrapping
When a modal popup, such as Notify or Drawer, is displayed, tabbing should work the same as it does for pages, in that the focus should circle around the browser UI when you leave the bottom of the content. `tabindex="0"` was added to `{{{a11y_wrap_focus}}}` to return focus to the first focusable element within the modal popup. 

