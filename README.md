# CTCSS / DCS Squelch for SDR#

A plugin for SDR# that opens the audio only for transmissions with a CTCSS tone or a DCS code you chose, shows the detected code on the SDR# waterfall, and has a sub-audible waterfall window (10 to 280 Hz).

Binary release only: the source code is not published.

This is an independent third-party plugin for SDR#. It is not made, certified or endorsed by Airspy.

## Screenshots

Illustrations (mock-ups) of the windows; the real windows follow the SDR# theme.

![The plugin window](docs/images/panel.png)

![The CTCSS / DCS window](docs/images/window.png)

## How it works

- The plugin listens to the demodulated audio below 330 Hz. CTCSS is found as a peak in the spectrum of that band (60 to 270 Hz, standard tones only); DCS is decoded from the 134.4 bit/s stream (Golay 23,12, one corrected bit per word).
- **Enabled** turns the squelch on. The audio opens when the detected CTCSS tone or DCS code is in a list. If both lists are empty, everything is heard.
- **CTCSS Tones / DCS Codes**: type the tones in Hz (`67.0 88.5`) or the DCS codes (`023 D047N 754I`) in the boxes, or tick them with the **CTCSS** and **DCS** buttons. A DCS code without N or I is accepted in both polarities.
- The same DCS signal can be read as several codes (D122N is also D535N and D225I). The audio opens if any of these readings is in the list, and the plugin shows the standard code.
- **CTCSS / DCS buttons**: a window with the tabs **Listen** and **Ignore**, a list of the standard tones / codes in each; a code ticked in one tab is unticked in the other; OK fills both boxes.
- **Ignore tones / Ignore codes**: codes that never open the audio, even when both lists are empty or the code is also in the list above. The note under each pair shows both counts, e.g. `3 tones / ignored 2`.
- **Show on Spectrum**: shows the detected code on the SDR# waterfall, from the VFO line to the right.
- The waterfall button opens the **CTCSS / DCS** window with the detected code, the audio state and the sub-audible waterfall.

## Install

Copy the folder `ms74ro.CTCSSDCS` of the archive into the `Plugins` folder of SDR# and restart SDR#. SDR# loads every `*.dll` in `Plugins` and its subfolders.

## Legal notice

Listening to radio communications may be regulated, and so may the use of tone and code squelch. Check the rules that apply where you live. This plugin is provided "as is", without warranty of any kind. You use it at your own risk and are responsible for following the laws that apply where you live. The author is not responsible for how it is used, including any illegal use, or for any damage or loss that results from using it.
