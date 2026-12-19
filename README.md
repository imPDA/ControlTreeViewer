# ControlTreeViewer

Simple tool for *The Elder Scrolls Online* addon developers to examine the UI control tree of any control in the game.

<img src="media/2026-05-15 175616.gif" height="300">

## Features

- **Hover highlight** — hover any UI control to highlight it.
- **Open in tree view** — press `Ctrl + LMB` over a control to open its top-level control in the tree, automatically expanded and scrolled to the selected control.
- **Expand / collapse** — click the `+` / `−` buttons to browse child controls.
- **Control details** — each row shows the control name and type; hidden controls are grayed out with a hidden icon.
- **Highlight from tree** — hover a row to highlight the matching control in the game UI.
- **Inspect in Mer Torchbug / Zgoo** — press `Ctrl + LMB` on a row to open the control in [Mer Torchbug](https://www.esoui.com/downloads/info2601.html) (if installed) or [Zgoo](https://www.esoui.com/downloads/info24-Zgoo-datainspectiontool.html).
- **Slash commands** — `/ctrltree` and `/controltree` toggle the window.
- **Movable window** — the window position is saved between sessions.

## Screenshots

**Hover a control to highlight it**

<img src="media/image-1.png" height="300">

**`Ctrl + LMB` on a tree row opens the control in Mer Torchbug (or Zgoo)**

<img src="media/image-2.png" height="300">

**Expand and collapse branches to see child controls**

<img src="media/image-3.png" height="300">

## Requirements

- [LibSurfaceTools](https://www.esoui.com/downloads/info4584-LibSurfaceTools.html) `>= 9` — required
- [Mer Torchbug](https://www.esoui.com/downloads/info2601.html) or [Zgoo](https://www.esoui.com/downloads/info24-Zgoo-datainspectiontool.html) — optional, used to inspect controls from the tree

## Addon API

```lua
-- Opens the control's top-level control in the tree, expands to the control and scrolls to it.
ControlTreeViewer.ShowInTree(control)

-- Shows the given control as the root of the tree.
ControlTreeViewer.ShowInTree(control, true)

-- Hides the window.
ControlTreeViewer.Hide()

-- Returns true if the window is hidden.
ControlTreeViewer.IsHidden()

-- Returns the last control passed to ShowInTree.
ControlTreeViewer.GetLastRequestedControl()

-- Returns true if the control currently has a visible row in the tree.
ControlTreeViewer.IsInView(control)
```