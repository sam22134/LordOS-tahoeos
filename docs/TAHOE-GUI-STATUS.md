# Tahoe GUI implementation checklist

Branch: `tahoe/macos-tahoe-interface`

## Implemented in this branch
- Dedicated Tahoe desktop entry point and visual token layer.
- Dedicated Tahoe window frame, using LordOS WindowShell, AppHost and window-manager APIs.
- Dedicated glass Dock, Control Center and translucent menu bar, with underlying SDK interactions retained.
- Translucent title bar styling with macOS traffic lights; retained native move/resize/snap and app-owned-frame handling.
- Dedicated Launchpad component; responsive grid adapts between 3 and 7 columns based on display width, avoiding a fixed six-column layout.
- Shared Dock, menu bar, Control Center, notification panel and shell models are reused for compatibility, pending visual and behavioral testing.

## Build and validation
Run from the repository root:
```sh
npm install
npm run build:theme -- tahoe
```
The builder supports theme names as arguments. The build must be executed in an actual checkout; GitHub API commits alone do not validate bundling or runtime.

## Manual test matrix before calling this production-ready
- [ ] Tahoe theme is listed in Settings > Appearance > Desktop style on a development build.
- [ ] Launchpad: search, categories, keyboard submit, open app, context menu and pin/unpin.
- [ ] Window controls: close/minimize/maximize, move, resize, snap, restore and focus.
- [ ] Linux windows with CSD and app-owned frames.
- [ ] Dock: magnification, drag/reorder, remove, Trash, minimize, autohide and multiple windows.
- [ ] Menu bar, Control Center, notification panel, system dialogs and screen edges.
- [ ] Display sizes, HiDPI, multi-display and RTL layout.
- [ ] Reduced motion, effects off, light/dark mode and CPU-only rendering.
- [ ] Login/greeter appearance is audited separately; desktop themes do not control greeter.
