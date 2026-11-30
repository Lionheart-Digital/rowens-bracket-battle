# Bracket Battle 🏈

A kid-friendly football bracket for an iPad. He plays the games in Madden, then types each final score here.
Everything saves on the iPad. There's no server, no account and no cost.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets it act like an app when added to the Home Screen |
| `icon-180.png`, `icon-512.png` | Home Screen icon |

## Put it on GitHub Pages (free, about 5 minutes)

1. Sign in at github.com and click **New repository**. Name it something like `bracket` and make it **Public**.
   Free GitHub Pages needs a public repo. The page just won't be listed anywhere.
2. On the new repo page, click **uploading an existing file**. Drag in the 4 files above, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**,
   **Branch: main**, folder **/ (root)**, and click **Save**.
4. Wait a minute or two. The page will appear at `https://YOUR-USERNAME.github.io/bracket/`.

To update the app later, upload the new `index.html` the same way. Saved brackets aren't affected,
because they live on the iPad, not on GitHub.

## Set up the iPad

1. Open the link in Chrome (or Safari).
2. To pin it: tap **Share → Add to Home Screen**. It then opens full-screen like an app.
3. **Choose one place and stick with it.** The Home Screen icon keeps its *own* saved data, separate
   from a regular browser tab. If you start in a tab and then switch to the icon, move the data over
   with **Grown-ups → Backup**, then **Restore**.

## Grown-ups area

Tap **🔒 Grown-ups** and answer the multiplication question.

- **Backup:** *Save backup file* (opens the share sheet: Save to Files, AirDrop or email) or
  *Copy backup code* (paste it into Notes or a text to yourself). A **red dot** on the
  Grown-ups button means it's been a while since the last backup.
- **Restore:** from a file or a pasted code.
- **Danger zone:** throw away the bracket (↩ Undo can still bring it back) or clear the Hall.

## What keeps him from losing a bracket

- Every game saves the moment he taps **Save game**. There's no save button to forget.
- A second copy of the last save is kept in case the main one gets damaged.
- **↩ Undo** reverses the last 25 actions, including starting a new bracket or throwing one away.
- Once a game has been played, a new bracket can't be started until the current one is finished,
  except from the Grown-ups area.
- Changing a winner warns him and lists exactly which later games would be erased.
- The page asks the browser for "persistent storage". Grown-ups shows whether it was granted.

**What can still wipe it:** clearing Chrome's browsing data or cookies, using a private/incognito tab,
or deleting the Home Screen icon. If a backup exists, those are all recoverable.

## Team logos

Logos load from ESPN's public image server, for personal, non-commercial use. They need internet.
If one doesn't load, a colored team badge (like **KC**) shows instead and everything else still works.
