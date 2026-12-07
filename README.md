# Seating Plan Maker

A classroom seating plan tool that runs entirely in your browser. It is a single HTML file with no build step, no dependencies and no server. Lay out your room, add your students, and let the shuffle button build a seating plan that follows your rules.

This was vibe coded using Claude. If there are any features you would like, just drag the HTML file into Claude or any LLM and tell it what changes you want.

## Quick start

1. Download `seating-planner.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Add tables and other objects from the side panel, then add student names.

Nothing you enter leaves your computer. The only thing the app stores in your browser is your theme choice. Use **Export class** to save your work.

## Features

### Building the room
- **Objects:** rectangle tables, round tables, lab benches, whiteboards, cupboards, teacher desks, doors and couches.
- **Move, rotate and resize:** drag to move, drag the round handle to rotate (snaps to 5°, hold Shift for 15° steps, hold Alt for free rotation), and drag the square edge handles to resize. Hovering over the rotation handle shows the angle.
- **Tables and chairs:** stretch a table with its edge handles to add chairs. Drag a chair to any side of a table, or use the **+** and **−** buttons next to the rotation handle. Tables can be switched between rectangle and round. Lab benches are always rectangular and start with no chairs.
- **Selecting several objects:** Shift-click to add or remove objects. Shift and double-click selects every object of the same kind. A group moves, rotates, resizes and aligns together.
- **Alignment:** the ↔ and ↕ buttons centre the selection in the room.
- **Doors:** a mirror button flips which side the door hinges on.
- **Labels:** double-click an object to change its label.
- **Room size:** drag the edges or corners of the room. It snaps to the grid, and hovering over a handle shows the size in grid boxes.
- **Class name:** shown in the top-left of the room. Click it to select it, then drag to move it.
- **Chair spacing:** chairs can't be placed where they would overlap another object, such as a neighbouring table.

### Students
- **Names:** click a name box to type a student's name.
- **Moving names:** drag a name onto another chair. If that chair already has a name, the old name goes to the unseated students box.
- **Unseated students box:** names dragged off chairs, names from deleted tables or removed chairs, and names you add with **+ Add name** live in the box at the bottom of the plan. Drag them onto chairs, or click one to rename it.
- **Clear names:** removes every name and tag (asks for a second click to confirm).

### Student tags
Open **Student tags** in the side panel to set rules for each student:

| Tag | Effect |
|---|---|
| Front row | Sits in the front-most seats (the top of the plan) |
| End of row | Sits at either end of a row of tables |
| Talkative | Never sits next to, in front of or behind another talkative student |
| Sit next to | Always seated side by side with a chosen student |
| Keep apart from | Seated as far from a chosen student as possible |

Tags belong to the student, so they stay with them when they move between chairs or into the unseated box.

### Shuffle names
**Shuffle names** seats every student, seated or unseated, following all of the tags. It tries many arrangements and keeps the best one. If some rules can't all be met, it still seats everyone and tells you which rules it couldn't satisfy. If there aren't enough seats, nothing changes and you get an error message.

**Shuffle preferences:**

| Preference | Default | Effect |
|---|---|---|
| Avoid recent neighbours | On | After importing a class, avoids seating students beside the same people as before (unless linked) |
| Everyone moves | On | After importing a class, avoids putting students in their previous seat |
| Fill the front first | Off | Keeps empty desks at the back. When off, students are spread around the room |
| Shuffle unseated students only | Off | Leaves seated students where they are and only places the unseated students |

The first two preferences use the arrangement in the class file you most recently imported.

### Saving and exporting
- **Export image:** saves a PNG that always uses the light theme, shows the room outline and student names, and leaves out the selection handles and the unseated students box. The image is centred on the room so it's symmetric.
- **Export class:** saves a `.json` file with the room, objects, names, tags, the unseated students and your shuffle preferences.
- **Import class:** loads a class file so you can make changes later.

### Other
- **Zoom and pan:** scroll to pan, hold Shift and scroll to zoom, or right-click and drag to pan. **Fit to view** shows the whole room above the unseated students box.
- **Undo and redo:** up to 100 steps.
- **Themes:** light by default, with dark and automatic (follows your system) options.
- **Help:** a **Help** button opens an illustrated guide inside the app.

## Keyboard shortcuts

Use Cmd on Mac and Ctrl on Windows and Linux.

| Shortcut | Action |
|---|---|
| Cmd/Ctrl + C | Copy the selected objects |
| Cmd/Ctrl + V | Paste |
| Cmd/Ctrl + Z | Undo |
| Cmd/Ctrl + Shift + Z (or Ctrl + Y) | Redo |
| R | Rotate selected objects by 15° |
| Shift + R | Rotate selected objects by −15° |
| Delete or Backspace | Remove the selected objects |
| Escape | Close the help and tags windows |

## Class file format

A class file is plain JSON, so you can keep it in version control. Top-level fields:

| Field | Contents |
|---|---|
| `className` | The class name |
| `room` | Position and size of the room (`x`, `y`, `w`, `h`) |
| `title` | Position of the class name (`x`, `y`, or `null` for the default) |
| `items` | The tables and other objects, including each chair's side, slot and student name |
| `bank` | Names in the unseated students box |
| `tags` | Tags for each student, keyed by name |
| `prefs` | The four shuffle preferences |
| `version` | Format version |

Missing fields get sensible defaults.

## Known limitations

- Nothing is saved automatically. Export your class to keep your work.
- Tags are matched by student name, so two students with the same name share tags.
- Shuffling is best-effort. Very demanding combinations of tags may not all be satisfiable.
- The room layout, not the on-screen colours, drives the export, so the exported image always looks the same whichever theme you use.

## Browser support

Any recent version of Chrome, Edge, Firefox or Safari. The app uses standard browser features only.

## Licence

Apache-2.0 license
