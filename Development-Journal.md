## What you may find here

This section shows snapshots during the development: features added, bugs fixed, application screenshots, evolution, etc.

It is not intended to be exhaustive though.

### Day 1

With [vite](https://vitejs.dev/) and a mega simple layout, the project is started!

There is also some logic that was sketched on paper, including workflows, components, pages, and possible future features.

Basically, the main page should include

- toolbar: save, preview, etc.
- component palette
- variables
- main canvas
- properties palette
- application tree

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/0a3d2473-b0c1-411e-86ed-628d7db61c85)

### Day 2

Slightly better layout and drag and drop functionality! 🥳

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/5b9d5ccb-b633-41c3-925b-92f0765e9c0d)


Using the cool [dnd kit](https://dndkit.com/), we are able to drag and drop a few components into the canvas.

What now works (even if barebones):

- dragging
- dropping (known delta coordinates)
- dynamic creation of components
- canvas highlighted when component hovering
- canvas should be ready for positioning components (relative / absolute), including scrollbar when overflowing

### Day 3

Visually there is not much of a difference with respect to Day 2, but functionally it is quite something (at least I like to think that).

- Added [zustand](https://github.com/pmndrs/zustand) to manage state (list) of components added to the canvas
- Better positioning of dragged components (long story short, solved some positioning issues due to e.g., having the component palette scrolled-down before dragging; custom dnd kit modifiers and collision detectors where used)
- Using [Ant Design](https://ant.design/) for (re-)usable components

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/9393fb67-2b52-43fb-9c4e-70683d511a56)

### Day 4

New features:

* More accurate component positioning and better dragging experience
* Selectable components (will be useful later on for the _Component Palette_)

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/28141068-a065-4527-a3ef-474bd2a405a9)

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/986d9708-4ce1-4a88-8657-c3f567a3e080)

Once again, visually not much has changed. It seems positioning components with `position: absolute` in a `position: relative` container in dnd kit is not that much fun, meaning that the `left` (etc.) attributes of the dragged component is no longer that of the dragged one, but of the inmediate container. 

Rendering components dynamically based on an array works perfectly, until you decided to filter out some of the components. Should have been caused by a poor ID or Key for the mapped components, but that was OK.

The first issue got solved editing how the `measuring` prop in the `DnDContext` works [(more info)](https://github.com/clauderic/dnd-kit/issues/50). For the second, keeping the display of the component been dragged in the canvas solved the issue, but it also improves UX. Initial position of the dragged component is greyed out, to keep it as a reference.

### Day 5

Main new features

* Default components (default size, text, etc. depending on each component)
* Properties palette (properties editor); re-uses ant design components
* Better TS types for component properties
* ant design theme (currently fixed as dark mode)

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/8437ad08-bc4b-49bb-bff0-aa8b21a28a88)

### Day 6

Minor improvements and fixes, including:

* Now _both_ relative (percentual) and absolute (px) positioning work! 🥳
* Properties editor working as well, for a very limited number of properties additional to positioning and size ones
* Added _Preview_ and _Modelling_ status, so that user can see how the components behave too

### DAY 7

* Dependent properties; example: giving a specific value for property X might make property Y not editable.
* Contextual help

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/3362ce8e-cf71-4ed7-a8c9-4c3fb8e80b44)


### DAY 8

* Properties are grouped by topic into collapsable / expandable containers
* _Delete component_ feature available; also as keyboard shortcut!
  * **Note**: these things might seem like nothing (and they are), but the logic behind is quite interesting (and almost messy), including tracking onKeyUp and onKeyDown events of several keys; of course it also makes the user's life easier
* Selection of multiple components (with _Control_ down); and their deletion on _Del_ pressed!

![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/4a3decd9-1b13-473b-8536-035834abfa4c)


![image](https://github.com/franciscocgue/craftify-wiki/assets/106153585/aeefe101-99c3-4175-8700-7c6173dc7062)


### DAY 9

* Removed constraint on canvas bottom side: components can be dragged further down ("outside of 100vh")
* Default y (top) when creating component is px ("anchor") instead of % (relative); copes better with previous change
* x (left) and width defaults on the other hand, changed to relative, to be more responsive and simple for the user
* fix: dragging showed "old size" when dragging after window was resized
* feature: center align horizontally
* feature: resizable components by dragging on the canvas


### DAY TODO

* Brainstorm: how to simplify positioning
  * flexbox containers where components can be dragged
  * y (top) always px; never %; set proeprty as hidden (??)
  * when aligning, position type of reference component (first selected component) is passed on to other components: xUnit and yUnit; both x and y must be re-converted to appropriate unit. Question: change width and height units on aligning (??)
  * Offer possibility to have not only % or px, but also calc css formula? (for advanced users); advantage: it could be similar to having right anchor, eg. (width = 100% - left - distance to right side)
  * Improve aligning options (center horizontally, vertically, align top, align left, ALIGN RIGHT, ALIGN BOTTOM (even if bottom and right css positioning not used; how to do?))


* Copy component from canvas (control + dragging)
* properties with different type: text, number, dropdown (include options in component config: eg px | %, or target = _blank | etc.)


Feedback


Creating a properties editor section for a low-code interface design application involves several considerations to ensure the best user experience and streamline the process. Here's a detailed breakdown of the approach:

    Clear and Intuitive Layout:
        Design the properties editor with a clean and intuitive layout. Use a familiar interface design language to ensure users can quickly understand how to interact with it.
        Group related properties together to avoid clutter and confusion. For example, group visual properties like color, font, and size together, while keeping behavioral properties like interactions and animations separate.

    Drag-and-Drop Functionality:
        Implement drag-and-drop functionality within the properties editor to allow users to easily rearrange properties according to their preferences. This feature enhances customization and adaptability for different users.

    Component Selection and Editing:
        Provide users with the ability to select components either directly on the canvas or through a dropdown menu in the properties editor. This ensures flexibility in selecting components for editing.
        Once selected, display relevant properties for the chosen component dynamically within the editor. Hide irrelevant properties to avoid overwhelming users with unnecessary information.

    Property Grouping and Organization:
        Group properties logically based on their functions and characteristics. For instance, group size-related properties like width, height, and alignment together.
        Use collapsible sections or tabs to organize properties further, allowing users to focus on specific aspects of component customization at a time.
        Implement a search or filter functionality to help users quickly find specific properties, especially in scenarios where there are numerous properties to manage.

    Live Preview and Feedback:
        Provide a live preview of changes made to properties directly on the canvas. This immediate visual feedback enables users to see how adjustments impact the component's appearance and behavior in real-time.
        Implement undo/redo functionalities to allow users to revert changes easily in case they make mistakes or want to backtrack.

    Customization Options:
        Offer advanced customization options for power users while keeping the interface simple for beginners. Provide access to CSS or code editors for users who want more granular control over component styling and behavior.
        Incorporate pre-defined templates or presets for common design patterns or components, enabling users to start with a base design and customize from there.

    Responsive Design and Positioning:
        Include options for specifying component size and positioning within the properties editor. Allow users to input precise values or utilize visual controls like sliders and drag handles for more intuitive adjustments.
        Implement responsive design controls to enable users to define how components behave across different screen sizes and resolutions.

    Documentation and Help Resources:
        Include tooltips or inline help text to provide contextual guidance for each property. This helps users understand the purpose and impact of specific settings without leaving the editor.
        Offer comprehensive documentation and tutorials to assist users in mastering the properties editor and making the most out of its features.

By incorporating these considerations, you can create a properties editor section that offers a seamless and efficient user experience, catering to both novice and experienced users in a low-code environment.