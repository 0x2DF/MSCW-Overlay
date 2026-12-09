# For developers

**Run from source.** You need Python 3.10 or newer, and [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) for map names.

```
py -3 -m pip install -r requirements.txt
run.bat
```

**From source on macOS:** `brew install tesseract`, then `python3 -m pip install -r requirements.txt` and `python3 maple_exp.py`. Allow your Terminal (or Python) in Screen Recording instead of the app.

Everything that differs between Windows and macOS (finding the game window, screen scaling, hotkeys, the one-copy-at-a-time lock) is in `platforms/`: one `Platform` interface in `base.py`, one implementation per OS, and `create_platform()` picks the one for the OS it's on.

**Build the download** (puts `Maple-Classic-Exp-Overlay-v<version>.zip` in `release/`, and a copy to use right away in the project folder: `Maple Classic Exp Overlay.exe` with its `_internal` folder):

```
py -3 -m pip install -r requirements.txt pyinstaller
py -3 build.py
```

**The Mac download** is built by `build_macos.py` on a Mac (Apple Silicon or Intel, for the Mac it runs on); how to use it is at the top of that file. `check_macos.py` checks the result.

**Local only:** this branch has no network code at all (no update check, no sharing, no health reports, no sending of bug reports, no links that open a browser). `tests/test_logic.py` checks that none comes back.

**Run the tests:**

```
py -3 tests/test_logic.py
py -3 tests/test_screen.py
py -3 tests/test_ui.py     # opens the real window for a few seconds (the notes box)
```

To build with exactly the packages the releases use: `py -3 -m pip install --require-hashes -r requirements-build.txt`.

GitHub runs the logic tests on every push ([Tests workflow](../.github/workflows/tests.yml)). The [Build workflow](../.github/workflows/build.yml) builds the download on GitHub (Actions tab, **Build**, **Run workflow**), runs all the tests first, and signs the .exe once code signing is set up. Pushing a version tag also attests the zip and drafts the release with it; releases are only ever made that way.

**The stats site** (upstream's; this branch's app never talks to it) is in `server/`: a Cloudflare Pages site with a D1 database (free tier). The page is `server/public/`, the API is `server/src/index.js`. `npm --prefix server install`, then `npm --prefix server run dev` runs it locally, `py -3 server/test_server.py http://localhost:8787` tests it, and `npm --prefix server run deploy` puts it online.

**How it reads the screen:**
- It finds the `MapleStory.exe` window, then the EXP numbers (like `12,345 [12.34%]`) in the status bar.
- Each digit is resized to a standard size and compared against saved examples of the game's font in `assets/`.
- A reading only counts if the EXP and % agree with how much EXP that level needs, so misreads are ignored.
- Mesos are read the same way. The mesos box is found by its outline, which also works while the inventory is see-through.
- The potion counts, your level (the orange **LV** badge) and the EXP number are read with the game's own font, drawn from `assets/fonts_v2/`; the party size by the exact shape of the party list's HP bars (`assets/party_shapes.json`). The older EXP reader and party count stay as a backup. Mesos are still read the older way; a newer mesos reader runs in a test mode that only compares and never changes a number you see; the local health record counts how often the readers agree.
- The party size is the number of HP bars in the party list.
- Map names are read with Tesseract.
- Settings, the log and `errors.log` are saved in `%APPDATA%\MapleEXP` (`~/Library/Application Support/MapleEXP` on macOS; from its old name, Maple EXP/hr, so updates keep them).

## Forking or changing this code

[MIT](../LICENSE) lets you change and share this code. This branch is cut off from the upstream site (mcwo.app) and from GitHub's API: the app sends nothing anywhere.
