## Bugs:
  - [ ] UI handles (this is also a bad word) do not account for angle offset anymore
  - [ ] something in groups has broken undo/redo
  - [ ] maps are missing undo/redo
  (broken undo/redo is currently blocking the ability to produce a save file)
## Tabbed groups/maps UI
  - [ ] Buttons below/associated commands: toggle vis, add to selection, open settings (doubleclick?)
    - [x] visibility toggle
    - [x] “select this group”
    - [x] name
    - [x] display color
    - [ ] hide prob not super useful, add if needed
    - [ ] delete group
  - [x] Improve mapping editing ui panel
    - [x] add/remove relevant buttons when in mapping mode
    - [x] mapping type dropdown
    - [x] name
## (2d) mapping features
  - [x] basic mapping-points-to-plane
    - [x] handle widget refactor
    - [x] discoverable “you-can-rotate-this-if-you-drag-the-handles” hint
    - [ ] move 2d widget to centroid
    - [ ] align axis of widget parallel with chosen line (can achieve with snapping pos/angle to points, I think)
    - [x] make center of widget a transparent reticule instead of block to see through
    - [ ] snapping position/angle to points
    - [ ] preview of mapping without explicitly editing: render plane/axes in 3space
  - [ ] additional view controls
    - [ ] check if points fit on a plane, if so snap camera to plane
    - [ ] camera roll rotation via handle or other tools, to avoid gimbal-lock annoyance (maybe not necessary given widget-rotation)
    - [ ] pan view
    - [ ] this maybe implies that “this group” should potentially have its own point cloud
    - [ ] “lock view” button
  - [ ] polar axis widget which looks different (one axis arrow and a thin-lined circle)
  - [ ] 3d mapping tools
    - [ ] surprisingly easier than 2d?
    - [ ] polar axes widget
    - [ ] cartesian axes widget
    - [ ] cylindrical mapping might be useful too
    - [ ] rename the current thing to like Cartesian3d to be consistent plus it looks better
    - [ ] color/mark points based on location
  - [ ] 1d mapping tools
    - [ ] click points in sequence, maybe?
    - [ ] rearrangeable/dragging list of points also
  - [ ] programmable mapping?
    - [ ] litegraph, input 3d+strip/pixel #, output a coordinate in a space?
    - [ ] or maybe just a more programmer-centric interface: “here is a list of coordinates for this group, please paste a list of translated coordinates” since mappings are not dynamic…
## Toolbox stuff
  - [ ] Show currently active tool
    - [ ] distinctive cursors
  - [ ] Make more modal, less individual-command
  - [ ] Momentary-holding-key controls for view rotation, regardless of tool mode?
    - e.g. holding ?control? always rotates
## Selection tool friendly ui things
  - [ ] make selected points bigger (this is surprisingly hard)
  - [ ] Highlight the point that’s about to be selected before clicking, taking slop radius into account
  - [ ] Highlight points which would be selected by a plane/line
  - [ ] Experiment with “nearest point to where you clicked” vs. “exactly the point you clicked on”?
  - [ ] More control over adding to/subtracting from selection
## Misc UI
  - [ ] Make fog less aggressive
  - [ ] Add option to show points hidden for sake of selection (e.g. behind clipping plane) as dark gray / transparent instead of invisible
  - [ ] Rearrange the ‘render settings’ window?
  - [ ] Add a utility to select colors for visibility
## pattern ui
  - patterns are like files
  - we’ll want a ui metaphor, probably like a directory tree, for managing them
  - we’ll probably want save states as well as an undo history
  - [x] stopping a pattern should stop displaying the pattern color
  - [x] default-parameter config
  - [ ] don’t close right-click menu on mouse-out
  - [ ] need some way to normalize coordinates
    - [ ] maybe: additional environment inputs: xBounds, yBounds, etc
    - [ ] maybe: normalizeX, normalizeY, …
  - [ ] Wondering if I should break up “Cartesian2DInput” into a more piecewise series of nodes that can be added to the pattern at will instead of always-there
  - [ ] Need to work out the data flow between the precompute stage and the pixel stage
  - [ ] Need to make switchable mapping types
  - [ ] Use requestAnimationFrame instead of setInterval
## Major features:
  - [ ] Build a pattern maker
    - [x] LiteGraph seems okay
  - [ ] Build a sequencer
    - [ ] use OSC / MIDI for sequencing
  - [ ] Build the presentation layer
  - [ ] Build the actual pixel pushing backend
  - [ ] Palettes
  - [ ] Saving/Load
  - [ ] Frontend people at Karmic say that the world has converged on npm, not bower; should maybe switch?