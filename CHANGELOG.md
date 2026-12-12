# Changelog

All notable changes to `winpad-x11` are documented in this file.

## [1.7.0] - 2026-12-12

### Added & Improved
- **2-finger Edge Scroll Auto-Continue (`edge_scroll_slide = true`):** Scrolling with two fingers into the outer `6.5 mm` border/corner of the touchpad seamlessly continues scrolling vertically or horizontally (`XTest` `Button 4/5/6/7`, `0%` idle CPU) until you pull back inward or lift your fingers. Auto-matches XFCE `ReverseScrolling` (`pointers.xml`) via `edge_scroll_natural = auto` (default Windows Natural Scrolling).
- **Shared Edge-Zone Helper & Click-Hold Guard:** Unified edge intrusion math (`compute_edge_intrusion()`) between 1-finger edge drag (`edge_drag_slide`) and 2-finger edge scroll (`edge_scroll_slide`), guarded stationary physical click-hold on the bottom edge (`>= 2 mm` travel or inner entry required), and preserved explicit `four_finger_v_thresh_mm` order in config parsing.

## [1.6.0] - 2026-12-08

### Added & Improved
- **Midnight Sakura Pink Theme (`theme = sakura | fluent`):** Native C palette switching in both the Cairo ARGB Workspace OSD (`winpad-gestures.c`) and Live Task View (`winpad-taskview.c` / `WINPAD_THEME=sakura`), refined to match [midnight-sakura-xfce](https://github.com/mudmini009/midnight-sakura-xfce) (`#0d0911` Obsidian Plum, `#150f1c` Elevated Surface, `#ff85b8` Sakura Pink, `#ffb3d9` Soft Blossom, `#c49bff` Twilight Lavender, `#f8dfe9` Soft Blossom Text).
- **Updated Docs & Sakura SVG Artwork:** Refreshed `assets/banner.svg`, `assets/gestures.svg`, `assets/osd-preview.svg`, `assets/taskview-preview.svg`, and `README.md` with the dual-theme palette table and updated footprint stats.
- **OSD & Alt+Tab Polish:** Added `cairo_surface_flush` before `XFlush`, Latin OSD font fallback, Workspace header clarity, and strict corner locking on fast 3-finger `Alt+Tab` swipes.

## [1.5.0] - 2026-11-26

### Added
- **Configurable 4-finger Tap (`four_finger_tap`):** Added clean multi-finger tap detection (`is_clean_tap()`) supporting `play_pause` (`XF86AudioPlay` media toggle, default on Xubuntu with zero extra popups/deps), `notifications` (`xfce4-notifyd-config`), `taskview`, `show_desktop`, `super`, `off`, and custom `four_finger_tap_cmd`.
- **3-finger Tap → `Super` / Search (`three_finger_tap = super`):** A quick 3-finger tap sends `Super_L` (opening Whisker Menu / Search on Xubuntu, or any custom `three_finger_tap_cmd`), automatically muting touchpad Middle Click (`Button 2`) while active and restoring it cleanly on exit or `three_finger_tap = off`.
- **1-finger Double-Tap / Click-Drag Edge Auto-Slide (`edge_drag_slide = true`):** Reaching the outer border/corner of the touchpad while dragging continues gliding the cursor smoothly at 60fps via `XTestFakeRelativeMotionEvent` until you pull inward or lift your finger (`0%` idle CPU).
- **GitHub Actions CI & Issue Templates:** Dual `ubuntu-22.04` / `ubuntu-24.04` build checks (`-Wall -Wextra -Werror`, both `XComposite` and fallback modes), bug/feature templates, and `assets/osd-preview.svg`.

## [1.4.0] - 2026-11-26

### Changed
- **Windows-authentic 4-finger desktop switching:** Changed default 4-finger horizontal behavior (`four_finger_scrub = false`) to switch **one Virtual Desktop per swipe** (`D1 → D2` per swipe), matching Windows 10/11 Precision Touchpad ergonomics. Set `four_finger_scrub = true` in `~/.config/winpad-gestures.conf` to opt back into continuous multi-desktop scrubbing.
- **Boundary-clamped 3-finger `Alt+Tab` & Task View scrubbing:** Both `Alt+Tab` scrubbing (via `_NET_CLIENT_LIST` window filtering) and Task View Left/Right card selection now **stop cleanly at the first and last window** instead of wrapping around. Also handles starting `Alt+Tab` when no normal window is focused (e.g. desktop / Show Desktop).

### Improved
- **Upgraded Task View (`winpad-taskview`) visuals & speed:**
  - Added `on_draw_card()` with a lightweight 3-ring cyan-to-violet outer aura, radial spotlight, luminous gradient border, top specular edge, and top accent pill bar on the selected window card.
  - Added an `Active` pill badge on the previously focused window, frosted pill badges on minimized/off-workspace icon cards, header accent bar + live search hint chip, and theme-independent `6x6` Cairo indicator dots on the bottom Virtual Desktops dock.
  - Added cached ambient backdrop rendering (`g_bg_cache`), skipped redundant `XComposite` round-trips for minimized/off-workspace windows at startup, added lazy `XComposite` thumbnail capture on desktop switches while Task View is open, added `libwnck 43+` (`WnckHandle`) compatibility alongside `libwnck < 43`, and fixed middle-click card removal.
- **Daemon & OSD polish:** Added 15 ms frame-rate throttling + time-compensated glide on the Fluent OSD, `4 -> 3` finger liftoff anti-misfire lock (`four_f_locked`), `SYN_DROPPED` recovery, and clean default signal restoration in forked children.

## [1.3.1] - 2026-11-26
- Double-buffered zero-flicker ARGB OSD, per-monitor Task View placement (`gtk_window_fullscreen_on_monitor`), universal `scripts/setup.sh`, and `make uninstall`.

## [1.3.0] - 2026-11-26
- Continuous 4-finger desktop scrub, fast multi-finger landing merge (`55 ms`), and 60fps sliding Fluent OSD.

## [1.2.0] - 2026-11-26
- Primary-monitor 32-bit ARGB Fluent Desktop OSD via XRandR and Windows 11-aligned 3/4-finger default directions.

## [1.1.0] - 2026-11-26
- Windows 11-style bottom Virtual Desktops dock in `winpad-taskview` and 3-vs-4 finger settle window.

## [1.0.0] - 2026-11-26
- Initial release: pure C `evdev` + `X11`/`XTest` gesture daemon (`winpad-gestures`) and lightweight live `XComposite` Task View (`winpad-taskview`).
