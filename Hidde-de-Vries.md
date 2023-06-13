# Modal Mischief & Dialog Dilemmas

## About the Speaker
The speaker is a frontend developer who has worked on accessibility projects and has freelanced for the government. They are familiar with W3C standards.

## Tips
- Create a blog page

In the beginning, content was linear, but now we have overlapping content.

## Terminology

### Modal vs Non-modal

- A modal element restricts user interaction with everything else on the page. It should be used sparingly. An example is the Patagonia website.
- A non-modal element allows interaction with other elements on the page, unlike a modal. Examples include menu buttons and chat widgets.

### Light vs Explicit Dismiss
- Light dismiss refers to an element that automatically hides when clicked outside or scrolled.
- Explicit dismiss requires the user to take an action to close the element.

### Z-index - Top Layer

The top layer is a layer above everything else. By using z-index, elements can be stacked on top of each other. The highest number for z-index is usually 9999, but some browsers may allow higher values.

### Backdrop

Sometimes elements have a backdrop. Top layer elements have a built-in styleable backdrop.

### Keyboard Focus Trap

Sometimes, it is necessary to prevent users from exiting a component using the Tab key. This is usually a temporary restriction.

## Patterns

A component that contains an action or task to perform.

### Dialog

- Dialogs present options to the user, such as "Do you want to continue? Yes or No." They can be modal or non-modal.
- For modal dialogs, the outside content becomes inert, while for non-modal dialogs, it remains interactive.
- Modal dialogs usually close when the user presses the Escape (Esc) key, while non-modal dialogs may or may not close on Esc.

### Modal Dialogue

- Modal dialogues have a similar structure to dialogs, but the outside content is made inert.
- Modal dialogues are usually on the top layer and may close on pressing Esc.

### Popover

- Popovers add behavior to elements but do not have a built-in role.
- Examples of popovers include datepickers, tooltips, teaching UI, and action menus.
- Popovers do not make the outside content inert.
- Top layer popovers are usually present, while top layer non-modal dialogs are not.
- Top popovers may close on pressing Esc, while non-modal dialogs usually do not.

### Anchor Positioning

Anchor positioning refers to positioning elements relative to an anchor point or element.

### Disclosure Widgets

Disclosure widgets are user interface elements used to display additional information or options that are not immediately visible. When clicked or tapped, they expand or reveal more information or options.

Example:

OPEN UI
A group that creates HTML elements.

Sometimes, browsers do not have the desired UI. This is where W3C standards come into play.