# Taskbar drag-to-desktop actions

A [Windhawk](https://windhawk.net) mod for Windows 11. Drag a taskbar button towards the desktop with the **left mouse button** and the mod runs the action you pick, as soon as the pointer leaves the taskbar. On Windows 11 that drag does nothing by default.

![Dragging a taskbar button to the desktop opens a new window](demo.gif)

[Español](README.es.md)

- **Mod id:** `taskbar-drag-to-desktop-actions`
- **File:** `taskbar-drag-to-desktop-actions.wh.cpp`
- **Version:** 1.0.0

## Actions

| Action | What it does |
|---|---|
| Jump list | Opens the button's jump list |
| Disabled | Nothing (Windows behavior) |
| New instance | Starts another instance of the app, like a middle click |
| Close | Closes the window of the group used most recently |
| Terminate process | Ends the processes of the group's windows (Store apps are skipped) |
| Minimize all grouped windows | Minimizes every window of the button |
| Close all grouped windows | Closes every window of the button |
| Maximize all grouped windows | Maximizes every window of the button |
| Restore all grouped windows | Restores every window of the button |
| Maximize | Maximizes only the window used most recently |
| Restore | Restores only the window used most recently |
| Sort grouped items alphabetically | Orders the group's windows by title |

Default: **New instance**.

**Side tolerance** (default 24 px): how far the button may drift left or right during the drag and still count as the pressed button. Raise it if a very sensitive mouse cancels the drag.

## Required configuration

- **Windows 11** with the taskbar at the bottom of the screen. Tested on 25H2 (build 26200).
- Only the taskbar of the **main monitor** reacts; taskbars on other monitors are not watched.
- The **"... all grouped windows"** actions and **Sort grouped items alphabetically** need combined taskbar buttons: Settings → Personalization → Taskbar → Taskbar behaviors → **Combine taskbar buttons and hide labels** → **Always**. With **Never**, every window has its own button, so those actions only affect that window and the sort has nothing to order.
- Windows of apps running **as administrator** can't be minimized, maximized, restored, closed or terminated from Explorer. The mod logs it and skips them.
- The settings show in Spanish when Windhawk's language is Spanish (`es-ES` translation), otherwise in English.

## Notes

- A plain click, and a drag inside the taskbar (reordering), are not affected.
- Sorting removes each window from the taskbar and adds it back in order (`ITaskbarList`). Until the app sets them again, a re-added window loses its thumbnail toolbar buttons, progress bar and overlay icon. Store apps are skipped.
- **Terminate process** skips Store apps (Settings, Calculator…): their window frame belongs to `ApplicationFrameHost.exe`, which hosts every running Store app, so ending it would close all of them.
- A press on a window that covers the taskbar (a fullscreen video or game, a topmost window) is ignored.
- Group actions handle up to 64 windows per button.- The mod hooks internal Explorer functions. A major Windows update can break it; Windhawk reports a missing symbol instead of loading it.

## How it works

1. **Gesture:** a low-level mouse hook (`WH_MOUSE_LL`) on its own thread inside `explorer.exe` follows a left-button press on the taskbar. It counts as a drag after `4 × SM_CXDRAG` px (at least 12), and fires when the pointer leaves the taskbar rectangle. Explorer swallows the button-up of a taskbar drag, so the mod does not wait for the release. A 50 ms poll with `GetCursorPos` covers the moments when the pointer is over an elevated window and the hook receives no events.
2. **Pressed button:** found by position among the buttons Explorer itself reported (`CTaskBtnGroup::SetBounds`, `CTaskListWnd::_SetActiveItem`), forgotten on `CTaskBtnGroup::Shutdown` and its destructor. The live task list is never enumerated. Overlapping buttons are resolved with `CTaskListWnd::_GetTBGroupFromGroup`; if the mod still can't tell which button was pressed, it logs it and does nothing.
3. **Action:** posted to the `MSTaskListWClass` window and run from the `CTaskListWnd::v_WndProc` hook on the taskbar thread. Window actions are posted messages (`SC_*`, `WM_CLOSE`); terminating and sorting run on worker threads that `Wh_ModUninit` waits for.

The mod never calls an Explorer function that returns an MSVC STL type, never calls AddRef/Release on Explorer objects and never frees memory it did not allocate.

## Install

Until the mod is published in the Windhawk catalog: Windhawk → **Create a new mod** → paste the contents of `taskbar-drag-to-desktop-actions.wh.cpp` → **Compile Mod** → **Exit editing mode**.

## License

MIT (Windhawk's default for mods without a `@license` field).
