# Desktop Shortcut Groups

A [Windhawk](https://windhawk.net) mod that groups desktop shortcuts the way
phones group apps.

Drag one shortcut onto another while holding **Ctrl+Alt**, and both move into
a new group. The group's icon shows a preview of the shortcuts inside it, and
clicking it opens them in a panel.

![Groups on the desktop](screenshots/main.gif)

## Features

- **Create groups** by dragging a shortcut onto another with Ctrl+Alt.
- **Add to groups** with plain drag and drop. No key needed once a group
  exists.
- **Phone-style group icon** with a 2×2 preview of the shortcuts, or 3×3 for
  larger groups. It follows the Windows light/dark theme.
- **Group panel:** click a group to see its shortcuts and launch one with a
  click. It opens in the center of the screen with a dimmed background, or
  next to the group.
- **Reorder** shortcuts by dragging them in the panel.
- **Remove** a shortcut from a group via its right-click menu, which also has
  the full Windows context menu.
- **Groups dissolve automatically** when only one shortcut is left.
- **Nothing is locked in:** a group is a regular folder. Disable or uninstall
  the mod and your groups are ordinary folders again.

## Installation

### From Windhawk (recommended)

Once the mod is published, open Windhawk, go to **Explore**, search for
**Desktop Shortcut Groups**, and click **Install**.

### Manually

1. Open Windhawk and click **Create a new mod**.
2. Replace the editor's content with
   [`desktop-shortcut-groups.wh.cpp`](desktop-shortcut-groups.wh.cpp).
3. Click **Compile Mod**, then **Exit Editing Mode**.

### Recommended desktop setting

Turn off **Auto arrange icons** (right-click the desktop → **View**). With
auto arrange on, Windows rearranges the icons itself, so a new group isn't
placed where the target shortcut was and shortcuts moved out of a group may
not land where you expect.

## Usage

| Action | How |
|---|---|
| Create a group | Drag a shortcut onto another while holding **Ctrl+Alt** |
| Add to a group | Drag a shortcut onto the group |
| Open a group | Click it (or double-click, depending on the settings) |
| Launch a shortcut | Click it in the panel |
| Reorder | Drag shortcuts in the panel |
| Remove from a group | Right-click it in the panel → **Remove from group** |
| Open as a regular folder | Shift+double-click the group, or **Open folder** in the panel |
| Rename / delete a group | Right-click it → **Rename** / **Delete** (a click opens the panel) |
| Close the panel | Click outside it or press **Esc** |

## Settings

| Setting | Options | Default |
|---|---|---|
| Default group name | Any text | `Group` |
| Grouping key | Ctrl+Alt, Shift+Alt | Ctrl+Alt |
| Open groups in a panel | On / off | On |
| Open with | Single click, double-click, Windows setting | Single click |
| Panel position | Center of the screen, near the group | Center |
| Background dimming | 0–100% | 50% |
| Dissolve groups with one shortcut | On / off | On |
| 3×3 grid for groups with more than 4 shortcuts | On / off | On |
| Group icon background | Windows theme, light, dark | Windows theme |

## How it works

A group is a regular folder on your desktop. The mod adds standard Windows
folder customizations to it:

- a hidden `desktop.ini` file that marks it as a group, stores the order of
  the shortcuts and points to the group icon,
- a hidden `groupicon-*.ico` file with the generated preview icon,
- the folder's read-only (or system) attribute, which Windows requires to use
  the custom icon.

They're only rewritten when a group's icon is out of date (its content, the
theme or the settings changed).

Because of that:

- Groups survive restarts, Explorer crashes and mod updates.
- If you disable or uninstall the mod, these files stay on purpose: groups
  become ordinary folders that keep their preview icon and shortcut order, and
  open in File Explorer. To make a group a completely plain folder, delete its
  `desktop.ini` and `groupicon-*.ico` files and clear its read-only attribute.
- You can manage a group's contents in File Explorer too. The mod picks up the
  changes the next time the group is opened.

## Limitations

- Only `.lnk` and `.url` shortcuts can be grouped with the grouping key.
- Shortcuts on the shared (Public) desktop need administrator rights to be
  moved, so they can't be grouped.
- Ctrl+Z doesn't undo grouping.
- With "Auto arrange icons" enabled, a new group isn't placed where the target
  shortcut was.
- The panel's blurred background requires Windows 11 22H2 or newer.

## Compatibility

Windows 11, 64-bit (tested). Windows 10 should work, but hasn't been tested.

## License

[MIT](LICENSE)
