# Bracket Battle 🏈

**A free, kid-friendly football bracket for tracking the games you play in Madden (or any football video game) on an iPad.**

**▶ Try it:** https://lionheart-digital.github.io/rowens-bracket-battle/

I built it for my 8-year-old: he plays each matchup on the console, then taps in the final score.
If your kid (or you!) would like it too, go ahead and use it, make your own copy, or help make it better.
There's nothing to install, no account to create, and nothing to pay for.

<!-- Tip: add a screenshot here, e.g. ![Bracket Battle on an iPad](docs/screenshot.png) -->

## Features

- **8, 16 or 32 teams.** Each team appears only once, and there are no AFC/NFC rules.
- **Three ways to make a bracket:**
  - 🎲 *Surprise me!* The app picks the teams and the matchups.
  - ✋ *I pick the teams.* The app mixes up who plays who.
  - 🧩 *I make every game.* You choose every matchup.
- **Big score pad.** No tiny keyboard, and tie scores aren't allowed.
- **"Which team were you?"** Each game remembers which side the player controlled, so you get a
  win–loss record per bracket and across all brackets.
- **Fix mistakes safely.** Changing a winner warns you and lists exactly which later games will be erased.
- **↩ Undo.** Steps back through the last 25 actions, even throwing a bracket away.
- **🏆 Hall of Champions.** Past winners, final scores, the teams you played as, and
  "Times YOU won it all". Tap one to see that whole bracket.
- **Written for young readers.** Short words, big buttons, and works sideways or upright.
- **🔒 Grown-ups area** behind a multiplication question: backup and restore, plus the delete buttons.

## Use it on an iPad

1. Open the [live link](https://lionheart-digital.github.io/rowens-bracket-battle/) in Chrome or Safari.
2. Tap **Share → Add to Home Screen**. It then opens full-screen, like an app.
3. Always open it from that icon. A Home Screen icon keeps its **own** saved data, separate from
   a regular browser tab.

Phones and computers work too. It's just designed with an iPad in mind.

### Where your data lives (please read)

Everything is saved in the browser's `localStorage` **on that device only**. Nothing is ever sent anywhere.
That keeps it private and free, but it also means:

- Clearing the browser's data or cookies, using a private/incognito tab, or deleting the Home Screen
  icon will erase it.
- **Make backups.** Go to **🔒 Grown-ups → Backup** and choose *Save backup file* (Files, AirDrop, email)
  or *Copy backup code* (paste it into Notes or a text). *Restore* brings everything back, on the same
  device or a new one.
- **The app reminds you.** A "Time to save a backup! Go get a grown-up" screen pops up after every
  finished bracket. It also pops up when the app opens if there are new games and the last backup is over
  3 days old. **Later** hides it for a day, and a red dot on the Grown-ups button means a backup is overdue.

To reduce the risk, the app saves after every game and keeps a second copy of the last save. It also
asks the browser for "persistent storage". The Grown-ups screen shows whether that was granted.

## Make your own copy

Want to change the name, colors or rules for your family? Fork it and host your own copy for free.

1. Click **Fork** at the top of this page.
2. In your fork, go to **Settings → Pages**, set **Source: Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
3. After a minute or two, your copy is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

Each copy, and each device, keeps its own saved brackets, so forking never touches anyone else's data.

### Use your own Home Screen icon

Replace `icon-180.png` (180×180) and `icon-512.png` (512×512) with your own square PNGs, keeping the
same file names. A photo, your kid's name or a favorite team's colors all work. Leave the corners
square, because iPadOS rounds them for you. If the app is already on the Home Screen, delete it and
add it again to pick up the new icon.

## Run it locally

It's one HTML file with no build step and no dependencies.

```bash
git clone https://github.com/Lionheart-Digital/rowens-bracket-battle.git
```

```bash
cd rowens-bracket-battle && python3 -m http.server 8000
```

Then open http://localhost:8000. You can also open `index.html` directly, but a local server
behaves more like the real site, for example for the Home Screen manifest.

### How the code is organized

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript, with no frameworks |
| `manifest.webmanifest` | Name, colors and icons for "Add to Home Screen" |
| `icon-180.png`, `icon-512.png` | Home Screen icons |

Inside `index.html`, the script is split into labeled sections: **TEAMS**, **STORAGE**,
**BRACKET LOGIC**, **RENDER**, **GAME ENTRY**, **BACKUP / RESTORE** and **ACTIONS**.
Saved data uses the `fb-bracket-v1` localStorage key. Backups are JSON tagged `"app": "bracket-battle"`.

## Contributing

Ideas, bug reports and pull requests are all welcome. This is a small family project, so keep it simple
and kid-friendly.

- **Found a bug or have an idea?** [Open an issue](https://github.com/Lionheart-Digital/rowens-bracket-battle/issues).
  For bugs, tell us the device and browser you used and what you tapped.
- **Want to send a change?**
  1. Fork the repo and create a branch (`git switch -c my-idea`).
  2. Make your change and test it in a browser, ideally at iPad size. Play a few games, edit a
     result, use Undo, and try backup and restore.
  3. Open a pull request that explains what changed and why. A screenshot helps a lot.

**Guidelines**

- **Keep it one file with no build step**, so anyone can fork it and host it on GitHub Pages.
- **Write for an 8-year-old.** Use short words and big tap targets, and confirm anything that could lose progress.
- **Never break saved data.** If you change the saved format, upgrade old saves and old backups
  instead of throwing them away.
- **Keep it private.** No accounts, tracking or analytics, and no sending data off the device.

Some ideas if you're looking for something to work on:

- Best-of-3 series for later rounds
- Read-aloud buttons for early readers
- Offline logos (service worker caching)
- Brackets with byes for team counts that aren't 8, 16 or 32
- More languages

## License

[MIT](LICENSE). You're free to use it, copy it, change it and share it. Just keep the license notice.

## Logos and trademarks

Team logos load from ESPN's public image server and are shown for personal, non-commercial use.
If one can't load, for example when offline, a colored team badge (like **KC**) shows instead.

Bracket Battle is a fan-made project. It is **not affiliated with, endorsed by or sponsored by** the NFL,
its teams, EA Sports or Madden NFL. Team names and logos are trademarks of their respective owners.
