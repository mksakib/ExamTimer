# Exam Hall Timer

A customizable countdown display for exam halls. Run several clocks at once, show them on a projector, and let colors, sounds and announcements keep everyone on track.

> **Important: this app is designed only for 16:9 displays (projectors, TVs and widescreen monitors).**
> The whole page is laid out inside a fixed 16:9 frame so every clock fits on one screen without scrolling. On other aspect ratios (4:3, portrait, phones) the page is letterboxed with white bars, so it will look small. Always present it in fullscreen (press `F`) on a 16:9 screen.

## Features

- Several clocks on one screen; the layout adapts automatically from 1 to many clocks
- Huge, fixed-width digits (the time never jumps as seconds change), with a progress bar under each clock
- Colors change as time runs out: green, amber, orange, red; the last 10% pulses and a "PENS DOWN" banner shows at zero
- Announcements and beeps at halfway, 30, 10 and 5 minutes left, and at time up
- **Auto-start:** set a start time (for example 2:00 PM) and the clock starts by itself at that PC time and ends after its duration (for example 4:00 PM for a 2-hour exam)
- **Works offline:** after the page is open, no internet is needed; all timing uses the computer's clock, and running clocks survive an accidental page reload
- Presets with the same duration are merged into one clock (for example "1st & 2nd Semesters" or "3rd – 8th Semesters")
- Custom clocks with any duration and label
- +5 min / −5 min buttons for extra time or corrections
- Spotlight: click a clock to enlarge it
- Present mode hides all controls; a small return button brings them back
- Scrolling notice ticker (for example "Mobile phones must be switched off")
- Live 12-hour clock and date in the header
- White background for good readability in a hall
- Setup opens as a side panel over the clocks, so nothing is cut off; the whole page scales as one 16:9 canvas
- Choose 1 to 4 columns or let the layout pick automatically; each clock shows its end time
- Editable title, subtitle, logos, presets and group word (no code needed)

## Quick start

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari). No build step or server is required.
2. Tap a preset to add a clock, or enter minutes and a label under **Custom**.
3. Press **Start** on a clock, or **Start all** (or the `Space` key). Starting once also allows sounds.
4. Press `H` for present mode and `F` for fullscreen.

## Auto-start and offline use

1. Set **Auto-start** to the exam start time (a PC time later today), then add the clocks. If the time has already passed, a warning is shown and the clock is added for manual start instead. Each new clock shows "Starts at ..." in blue with a countdown to the start.
2. You can also set or change a single clock's start time with the small time box on its card. Pressing **Start now** (or **Start all**) cancels the schedule and starts immediately.
3. At the start time the clock begins on its own, and the end time is always start time + duration, even if the page was opened late.
4. Offline: the app is one HTML file with no online resources. Open the page once (or download `index.html` and open it from disk) and it keeps working without internet. Running and scheduled clocks are saved in the browser and restored if the page is reloaded.
5. Keep the computer awake and the tab open on the display, and check the PC clock is correct, because everything follows it.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start / pause all clocks |
| `H` | Present mode on / off |
| `F` | Fullscreen on / off |
| `S` | Show / hide the setup panel |

Click a clock to spotlight it, double-click a clock's title to rename it.

## Customizing

Open **✏️ Customize title, logos & presets** in the setup panel:

- **Title / Subtitle**: the text in the header
- **Logos**: upload any number of images, remove them with the ✕
- **Group word**: the word after preset names (for example "Semester"); can be left empty
- **Presets**: rename, change the minutes, delete or add presets

Settings are saved in the browser's local storage on that computer. **Reset everything** restores the defaults. The default title and logos belong to the Dept. of CSE, Varendra University; replace them with your own before publishing.

## Host it on GitHub Pages

1. Create a new repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**, choose the `main` branch and the root folder, and save.
3. Your timer will be available at `https://<your-username>.github.io/<repository-name>/`.

## Technical notes

- A single self-contained HTML file with no dependencies
- Countdowns use the device clock (end timestamps), so they stay accurate even if the tab is briefly throttled
- Sounds use the Web Audio API and start only after the first click or key press, as browsers require
