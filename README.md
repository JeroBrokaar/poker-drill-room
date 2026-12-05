# Hold'em Drill Room: phone app (PWA)

A free installable web app. It works offline after the first visit and saves every decision you make on the device.

## Modes
Switch at the top between **Hold'em · 100bb** and **PLO · 40bb** (Rush & Cash). PLO mode has Learn (8 short lessons), Preflop (open or fold, 4 cards), All-in (call a flop shove in a 3-bet pot, judged against villain's range; their cards stay hidden until you decide), Postflop (optimized multi-street lines out of position against an aggressive, passive or tight villain, scored by EV against their range; a heuristic model, not solver output) and Outs (count straight outs and wraps). History is shared.

## Files
Upload all of these to the root of a GitHub repo, keeping the `icons` folder:
- `index.html`: the app (the trainer plus a new **History** tab)
- `manifest.webmanifest`: app name, colours and icons
- `sw.js`: offline support
- `icons/`: home-screen icons

## Publish free on GitHub Pages
1. On github.com, click **New repository**. Name it e.g. `drill-room`, set it to **Public** (Pages is free for public repos), and create it.
2. On the repo page, click **Add file → Upload files**, drag in the files above (including the `icons` folder), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
4. After a minute your app is live at `https://<your-github-name>.github.io/drill-room/`.

## Put it on your home screen
- **iPhone / iPad (Safari):** open the link, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮ → Install app** (or *Add to Home screen*).

Open it once while online so it can cache itself. After that it runs offline.

## Your history
- Every answer is saved on the device (IndexedDB): drill, spot, your choice, the right answer and the time.
- The **History** tab shows accuracy per drill, your **repeat mistakes** (spots you got wrong most often come first) and a list of all decisions, filterable by drill or mistakes only.
- **Export backup** saves a `.json` file (on a phone it opens the share sheet, so you can save to Files or Google Drive). **Import backup** merges a file back in without duplicates. Use it to move history to a new phone, too.
- Data is per device and per browser. The app installed on the home screen is kept; plain browser tabs can be cleared by the browser. Export now and then to be safe.

## Updating the app later
Change the files, then bump `VERSION` in `sw.js` (e.g. `drill-room-v2`) and upload again. Phones pick up the new version the next time the app is opened online. Your history is not affected.
