# Privacy

What Maple Classic Exp Overlay keeps on your PC. This build (the `local-only` branch) **never sends anything anywhere**.

- **It never connects to the internet.** There is no update check, no sharing of 15-minute runs, no daily health report and no sending of bug reports. It has no buttons that open a website. The code that did these things has been removed, and a test checks that no network code is left in the app.
- **Your log, your notes and your settings stay on your PC**, in `%APPDATA%\MapleEXP` (`~/Library/Application Support/MapleEXP` on a Mac). Notes are part of your log file.
- **A copy of your log is kept for each day** (the last 7 days), in the `backups` folder next to it, so if anything ever goes wrong there's a recent one. To go back to one, close the overlay and copy it over `exp_log.json`.
- **Potions stay here too.** Your potion counts, prices and costs are only in your settings and log.
- **The health record** (`health.json` in the data folder) counts how well the overlay reads the game (for example how often it found the EXP bar). It stays on your PC and is only shown in a bug report you save yourself.
- **Bug reports** (⚙ > **Report a bug**) are saved in your data folder: a picture of what the overlay read and a `bug-report.txt` with the details, with file paths cut down to the file name and your Windows or Mac user name and computer name taken out. If you say yes, a picture of the whole game window is saved too, and it's deleted after 5 minutes because it can show chat and names. Nothing is sent: share the files yourself only if you want to.
- **Settings left by an online copy** (the update check, sharing, health reports and their IDs) are dropped when this build starts.
