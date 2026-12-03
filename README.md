# Hatch Rush

A 10-second retro pixel-art egg-hatching arcade game built with vanilla HTML, CSS, and JavaScript for **TechHub3** at King Abdulaziz University (FCIT), originally exhibited as *Button Counter* (forked from [`norahalhazab/Button_Counter`](https://github.com/norahalhazab/Button_Counter)).

## Live Demo

Play directly in your browser: **[https://button-counter-sand.vercel.app/](https://button-counter-sand.vercel.app/)**

You can click the egg or press **`Spacebar`** on the game screen to simulate the physical arcade button.

## How It Works

1. Enter a player name (up to 16 characters) on the start screen and click **Start**.
2. Click the power button (or press **`Spacebar`**) on the game screen to begin a **10-second** round.
3. Click the egg or mash **`Spacebar`** as fast as possible before time runs out:
   - **Egg cracking stages**: Transitions across 5 pixel-art stages (`egg1.png`–`egg5.png`) at `0`, `10`, `25`, `40`, and `60+` clicks.
   - **Hatch rumble & pop**: Escalates CSS shake animations (`rumble-1` at 10+, `rumble-2` at 25+, `rumble-3` at 40+, and stops when hatched at 60+) along with a click pop effect.
   - **Heart timer bar**: Cycles through 5 heart stages (`1.png`–`5.png`) every 2 seconds alongside the `10.0`s HUD countdown.
   - **Sound effects**: Plays `crack.mp3` on taps and `chick.mp3` once the egg hatches at 60+ clicks.
4. When the round ends, the top 5 leaderboard appears (persisted in browser `localStorage`) and displays a **NEW RECORD** trophy if you beat the global best score.

## Hardware Integration (TechHub3 Exhibition)

Built by the **TechHub Tech & Activities** team at **FCIT (King Abdulaziz University)** for the TechHub3 exhibition, the web game was paired with a physical red arcade button wired to an **ESP32** microcontroller.

- The ESP32 runs Arduino C++ firmware using the `BLE Keyboard` library to connect over Bluetooth and send wireless **`Spacebar`** keystrokes straight to the browser on every button press.
- The ESP32 firmware was flashed separately for the booth setup and is not included in this repository.

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Browser APIs**: `localStorage` (`pixel_button_counter_board_v1`), `HTMLAudioElement`
- **Typography**: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) via Google Fonts
- **Exhibition Hardware**: ESP32 + red arcade button (Arduino C++ with `BLE Keyboard`, flashed separately)
- **Optional / Unwired**: `firebase.js` contains a Firebase Firestore v12 configuration template (not currently imported in `index.html` or `app.js`)

## Project Structure

- `index.html` — Start screen, game HUD, egg stage, and leaderboard markup
- `style.css` — Pixel-art layout, custom button styling, and rumble/pop animations
- `app.js` — Game state, 10s timer, egg progression, Spacebar/click input, audio playback, and `localStorage` leaderboard
- `firebase.js` — Standalone Firestore setup module (currently unused)
- `assets/` — Pixel-art sprites (`egg1.png`–`egg5.png`, `1.png`–`5.png`, `bg.png`, `Start_Button.png`, `on.png`, `off.png`, `trophy.png`) and audio (`crack.mp3`, `chick.mp3`)
- `.vscode/launch.json` — Chrome debug launch config targeting `http://localhost:8080`

## Running Locally

Because the game loads relative assets and ES-friendly web resources, serve the repository root with any static HTTP server (for example, matching `.vscode/launch.json` on port `8080`):

```bash
git clone https://github.com/jalsaaq/Hatch-Rush.git
cd Hatch-Rush
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.
