# TechHub Button Counter

A retro pixel-art egg-hatching clicker game built with vanilla HTML, CSS, and JavaScript (forked from [`norahalhazab/Button_Counter`](https://github.com/norahalhazab/Button_Counter)).

## How It Works

1. Enter a player name (up to 16 characters) on the start screen and click **Start**.
2. Click the power button on the game screen to begin a **10-second** round.
3. Click the egg as fast as possible before time runs out:
   - **Egg cracking stages**: Transitions across 5 pixel-art stages (`egg1.png`–`egg5.png`) at `0`, `10`, `25`, `40`, and `60+` clicks.
   - **Hatch rumble & pop**: Escalates CSS shake animations (`rumble-1` at 10+, `rumble-2` at 25+, `rumble-3` at 40+, and stops when hatched at 60+) along with a click pop effect.
   - **Heart timer bar**: Cycles through 5 heart stages (`1.png`–`5.png`) every 2 seconds alongside the `10.0`s HUD countdown.
   - **Sound effects**: Plays `crack.mp3` on taps and `chick.mp3` once the egg hatches at 60+ clicks.
4. When the round ends, the top 5 leaderboard appears (persisted in browser `localStorage`) and displays a **NEW RECORD** trophy if you beat the global best score.

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Browser APIs**: `localStorage` (`pixel_button_counter_board_v1`), `HTMLAudioElement`
- **Typography**: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) via Google Fonts
- **Optional / Unwired**: `firebase.js` contains a Firebase Firestore v12 configuration template (not currently imported in `index.html` or `app.js`)

## Project Structure

- `index.html` — Start screen, game HUD, egg stage, and leaderboard markup
- `style.css` — Pixel-art layout, custom button styling, and rumble/pop animations
- `app.js` — Game state, 10s timer, egg progression, audio playback, and `localStorage` leaderboard
- `firebase.js` — Standalone Firestore setup module (currently unused)
- `assets/` — Pixel-art sprites (`egg1.png`–`egg5.png`, `1.png`–`5.png`, `bg.png`, `Start_Button.png`, `on.png`, `off.png`, `trophy.png`) and audio (`crack.mp3`, `chick.mp3`)
- `.vscode/launch.json` — Chrome debug launch config targeting `http://localhost:8080`
- `lib/`, `test/`, `pubspec.yaml`, `android/`, `ios/`, `linux/`, `macos/`, `web/`, `windows/` — Unmodified Flutter template files from the initial repository setup (not used by the web game)

## Running Locally

Because the game loads relative assets and ES-friendly web resources, serve the repository root with any static HTTP server (for example, matching `.vscode/launch.json` on port `8080`):

```bash
git clone https://github.com/jalsaaq/Button_Counter.git
cd Button_Counter
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.
