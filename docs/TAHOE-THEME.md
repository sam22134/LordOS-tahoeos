# Tahoe desktop theme

This experimental theme starts from Lord Flow's existing shell, window manager integration and SDK components, with a separate token layer. It is deliberately not a fork of the window-management engine.

## Implemented foundation

- Separate `themes/tahoe/` entry point and theme metadata.
- Reuses Lord Flow's menu bar, Dock, window frame, launcher, Control Center, notification center and menu components to preserve the existing behaviors.
- Separate token layer with more translucent menu, panel and Dock surfaces, while preserving accessibility toggles and Reduce Motion.
- References the existing wallpaper assets without duplicating them.

## Visual and interaction work remaining

1. Build custom Tahoe window chrome (consistent titlebar, traffic-light buttons, thin separators, unified corners) without altering app content.
2. Replace/rework menu bar and Dock visuals, including hover window previews and minimized-window previews by Trash.
3. Add a Tahoe-style Launchpad grid/search, folders, keyboard navigation and small-display scrolling.
4. Refine Control Center panels: network list, Bluetooth, sound and brightness; only show device controls when supported.
5. Audit app chooser, right-click menus, focus/Alt-Tab, file/link defaults and multi-window behavior.
6. Implement a Tahoe login/lock screen, wallpaper selection and first-login defaults separately from the desktop theme.
7. Build and run on the LordOS VM across CPU/GPU, low-memory and HiDPI profiles; verify no blur fallback makes text unreadable.

## Constraints

- Reuse the SDK/window manager and native renderer. No browser-engine desktop, no KDE dependency.
- Transparency and blur must be adaptive to the graphics path, user effects settings and reduced motion.
- Do not claim visual parity or functional completion before screenshot-based and interaction testing.
