---
date: 2026-12-24T23:59:00+07:00
feat:
  file: "niri-scrollable-tiling.png"
  desc: "Thumbnail of Niri scrollable tiling on Radova OS"
meta:
  file: "niri-scrollable-tiling.png"
  desc: "Niri banner, scrollable tiling desktop on Radova OS"
draft: false
title: "Radova Linux adopts Niri as its desktop environment"
terms: "Desktop"
issue:
  - "niri"
  - "wayland"
  - "scrollable tiling"
  - "desktop environment"
owner:
  - "muhammad-rafly"
  - "muhammad-ridho-nur-islam"
modified: 2026-12-24T23:59:00+07:00
published: 2026-12-24T23:59:00+07:00
description: "Niri was chosen because it is faster than Hyprland, arranges windows sideways, and provides shortcuts for launching applications."
---

# Radova Linux adopts Niri as its desktop environment

*Niri was chosen because it is faster than Hyprland, arranges windows sideways, and provides shortcuts for launching applications.*

Radova Linux now uses Niri as its desktop environment, Sultan Fajar said in an interview with Radova.

Niri is a *scrollable tiling Wayland compositor* written in Rust and developed openly on [GitHub](https://github.com/niri-wm/niri) under the GPL 3.0 license. Unlike conventional tiling that divides the screen into grids, Niri arranges windows in columns along an infinite strip stretching to the right. The screen displays only a portion of that strip, and users scroll across it to move between windows.

Sultan Fajar noted that the main reason for choosing Niri is its speed. “We chose Niri because it is faster than Hyprland,” he said.

Hyprland is another Wayland compositor widely used among Linux users. Niri's developers themselves highlight performance as a key focus in its design, noting that Niri has even run on older hardware such as a 2008 Eee PC 900.

Beyond speed, Sultan Fajar pointed to how Niri organizes the desktop layout. “It uses a scrollable tiling system, so the desktop expands sideways,” he said.

In Niri, opening a new window does not resize existing ones. Each monitor has its own strip, while workspaces are dynamic and stacked vertically. Niri also includes a native screenshot interface, an Overview mode to view all workspaces and windows at once, touchpad and mouse gestures, window tabs, and support for multiple monitors with mixed DPI scaling. X11 applications can still run through xwayland-satellite.

Niri reloads its configuration live, allowing setting changes, including shortcuts, to take effect without restarting the session.

According to Sultan Fajar, another aspect that makes Niri comfortable for daily use is its application shortcuts. “There are shortcuts to open applications, so users can launch them straight from the keyboard,” he said.
