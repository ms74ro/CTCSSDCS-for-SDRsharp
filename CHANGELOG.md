# Changelog

Changes since the first public release (1.6.1).

## 1.9.2

- The plugin saves its settings in `SDRSharp.config` under new names (`plugin.ms74ro.ctcssdcs.*`). Your existing settings are taken over automatically.

## 1.9.1

- The code shown on the SDR# waterfall is smaller, its border is thinner, and it starts just to the right of the signal line instead of covering the signal.

## 1.9.0

- A small button after each of the four boxes (**T** for tones, **C** for codes) opens the list window on the tab of that box: **Listen** for CTCSS Tones / DCS Codes, **Ignore** for Ignore tones / Ignore codes. The boxes keep their size.
- The **CTCSS** and **DCS** buttons at the bottom are removed: the T / C buttons replace them.
- The version number moved to the bottom of the plugin window, level with the waterfall button, its right edge aligned with the T / C buttons (it does not move when the window is resized), under the name `CTCSS / DCS`.
- When the window is made narrower than its settings, a horizontal scroll bar appears.
- **Select Tab on Code** and **Check for Updates** are on the same line.
- The plugin window shows all settings from the first opening.

## 1.8.0

- **Check for Updates** (new box in the plugin window, off by default): once a day the plugin asks GitHub whether a newer version exists and shows it next to the version number; a click on it opens the download page. Nothing is downloaded or installed.
- The gap between the **CTCSS** and **DCS** buttons is smaller.

## 1.7.0

- **Select Tab on Code** (new box in the plugin window, on by default): when a CTCSS tone or a DCS code is detected, the **CTCSS / DCS** tab is selected in SDR#, if the window is open and the plugin is enabled. 5 seconds after the last code, the tab that was selected before comes back, unless you selected another tab meanwhile. The keyboard focus does not change.
- The version number in the plugin window is now a link to the GitHub page of the plugin.
