# Release test checklist

Manual test plan for Desktop Shortcut Groups. Run it before each release,
top to bottom. Each step lists what to do and what should happen; tick it
off when it passes, and note the step number of anything that fails.

## 0. Setup

- [ ] **0.1** Windhawk is running and the mod compiles without errors.
- [ ] **0.2** Logging is on for the mod (mod page → **Advanced** → debug
  logging), and DebugView is capturing to a file.
- [ ] **0.3** On the desktop, create test shortcuts **A** to **J** (10
  shortcuts, for example to Notepad, Calculator, Paint and a few apps with
  square icons such as games).
- [ ] **0.4** Also put a text file **T.txt** and a regular folder **F** on
  the desktop.
- [ ] **0.5** Reset the mod's settings to their defaults.
- [ ] **0.6** In the desktop's View menu, turn **Auto arrange icons** and
  **Align icons to grid** off.

## 1. Installing and loading

- [ ] **1.1** Enable the mod → the log shows `Installed on window … (Progman)`
  and no errors.
- [ ] **1.2** Restart Explorer (Task Manager → Windows Explorer → Restart) →
  the mod installs again (log), and existing groups keep their icons.
- [ ] **1.3** Disable and re-enable the mod → no errors, desktop works
  normally in between.

## 2. Creating groups

- [ ] **2.1** Drag **A** onto **B** while holding **Ctrl+Alt** → **B** is
  highlighted while hovering; on drop, a folder **Group** appears where **B**
  was, with a preview icon of A and B. A and B are gone from the desktop.
- [ ] **2.2** The new group appears directly with its preview icon (never as
  a plain yellow folder).
- [ ] **2.3** Create a second group from **C** and **D** → it's named
  **Group 2**.
- [ ] **2.4** Drag **E** onto **F** (a regular folder) with Ctrl+Alt → no
  group is created (regular folders aren't groups); the usual Explorer
  behavior applies.
- [ ] **2.5** Drag **T.txt** onto **E** with Ctrl+Alt → no group (only
  shortcuts can be grouped).
- [ ] **2.6** Drag **E** onto **G** (a shortcut) with **Ctrl+Shift+Alt** →
  no group (keys must match exactly).
- [ ] **2.7** Drag **E** onto another shortcut **without** any key → no
  group; Windows' usual behavior (e.g. "Open with") applies.
- [ ] **2.8** Settings → Grouping key = **Shift+Alt** → Shift+Alt now groups,
  Ctrl+Alt doesn't. Set it back to Ctrl+Alt.

## 3. Adding to groups

- [ ] **3.1** Drag **E** onto **Group** with no key → it joins the group, and
  the icon updates immediately to show 3 shortcuts.
- [ ] **3.2** Drag **G** onto **Group** with Ctrl+Alt → it joins too.
- [ ] **3.3** Copy **T.txt** onto **Group** with **Ctrl** held → Explorer
  copies it; within a few seconds the group icon updates.
- [ ] **3.4** Select two shortcuts and drag both onto a group → both join.

## 4. Group icon

- [ ] **4.1** A group with ≤ 4 shortcuts shows a 2×2 grid.
- [ ] **4.2** Add a 5th shortcut → the icon switches to a 3×3 grid.
- [ ] **4.3** Remove it again → back to 2×2.
- [ ] **4.4** Settings → turn the 3×3 grid off → all groups show 2×2.
  Turn it back on.
- [ ] **4.5** Square app icons (e.g. game icons) have rounded corners in the
  preview; round icons (e.g. Edge) look unchanged.
- [ ] **4.6** Group icon background = **Windows theme** → switch Windows
  between light and dark mode → group icons follow within a few seconds.
- [ ] **4.7** Background = Light / Dark → icons change accordingly.
- [ ] **4.8** The group icon is as large as full-size app icons next to it.
- [ ] **4.9** Change the desktop icon size (View → Small / Medium / Large, and
  Ctrl+mouse wheel) → group icons stay sharp at every size.

## 5. Panel

- [ ] **5.1** Click a group → the panel opens in the screen center, growing
  out of the group icon, with the background dimmed.
- [ ] **5.2** Click a shortcut in the panel → it launches and the panel
  closes.
- [ ] **5.3** Open the panel, click outside it → it closes. Open it, press
  **Esc** → it closes.
- [ ] **5.4** Open the panel, switch to another window (Alt+Tab) → it closes.
- [ ] **5.5** Keyboard: arrow keys move the highlight, **Enter** launches.
- [ ] **5.6** **Open folder** button → the group opens in File Explorer.
- [ ] **5.7** A group with more than 16 shortcuts → the panel scrolls with the
  mouse wheel and shows a scroll indicator.
- [ ] **5.8** The panel follows the Windows light/dark theme and has a blurred
  background (Windows 11 22H2+).
- [ ] **5.9** Clicking on empty desktop space while a group is selected does
  **not** open the panel.

## 6. Panel settings

- [ ] **6.1** Open with = **Double-click** → a single click on a group only
  selects it; double-click opens the panel; in the panel, a single click
  selects and a double-click launches.
- [ ] **6.2** Open with = **Follow Windows setting** → behaves like File
  Explorer's "single-click/double-click to open" option.
- [ ] **6.3** Panel position = **Near the group** → the panel opens below the
  group; for a group in the bottom row, above it; for a group at the screen
  edge, it stays fully on screen. No dimming in this mode.
- [ ] **6.4** Dimming = **0** → no dimming; **100** → black background;
  **50** → clearly visible dimming.
- [ ] **6.5** Open groups in a panel = **off** → clicking a group opens it as
  a regular folder.
- [ ] **6.6** Shift+double-click a group (any setting) → opens it as a folder.

## 7. Reordering

- [ ] **7.1** Drag a shortcut to another place in the panel → the others slide
  aside; on drop, the new order sticks.
- [ ] **7.2** Close and reopen the panel → the order is kept.
- [ ] **7.3** Change the order of the first 4 (or 9) shortcuts → the group icon
  updates. Reorder only later shortcuts → the icon doesn't change.
- [ ] **7.4** Start a drag and press **Esc** → it's cancelled, the panel
  stays open.
- [ ] **7.5** Start a drag and drop outside the panel → cancelled.
- [ ] **7.6** A short click (no movement) still launches the shortcut.
- [ ] **7.7** In a scrolling panel, drag to the top/bottom edge → the panel
  scrolls.

## 8. Context menu and removing

- [ ] **8.1** Right-click a shortcut in the panel → the menu shows **Remove
  from group** on top and the Windows context menu below.
- [ ] **8.2** **Remove from group** → the shortcut appears in the first free
  desktop spot (not on top of another icon); the panel and group icon update.
- [ ] **8.3** Submenus (Send to, Open with) work.
- [ ] **8.4** **Properties** and **Open file location** work.
- [ ] **8.5** **Delete** a shortcut from the menu → within a few seconds the
  group icon updates.
- [ ] **8.6** Shift+F10 / the menu key opens the menu for the highlighted
  shortcut.

## 9. Dissolving

- [ ] **9.1** In a 2-shortcut group, remove one → the group disappears and the
  remaining shortcut takes its place.
- [ ] **9.2** Turn **Dissolve groups with one shortcut** off and repeat → a
  1-shortcut group remains. Turn it back on.

## 10. Groups as folders

- [ ] **10.1** Rename a group on the desktop → it keeps working, the icon
  stays.
- [ ] **10.2** Open a group in File Explorer → only the shortcuts are visible
  (desktop.ini and the icon file are hidden).
- [ ] **10.3** Add a shortcut to the group in File Explorer, then open the
  panel → the new shortcut is there and the icon updates.
- [ ] **10.4** Disable the mod → groups look like folders with the preview
  icon and open in File Explorer. Re-enable → they work as groups again.
- [ ] **10.5** Delete a group → it goes to the Recycle Bin with its shortcuts;
  restoring it brings back a working group.

## 11. Robustness

- [ ] **11.1** Multi-monitor (if available): the panel opens on the monitor of
  the group.
- [ ] **11.2** Different display scaling (e.g. 100% and 150%) → panel and icons
  are sized correctly.
- [ ] **11.3** Change several settings while a panel is open → nothing breaks.
- [ ] **11.4** Uninstall the mod → the desktop works normally, groups remain
  folders, no errors.
- [ ] **11.5** Throughout the test, the DebugView log shows no unexpected
  errors.

## Cleanup

- [ ] Remove the test shortcuts, files and groups.
- [ ] Restore the mod's settings.
