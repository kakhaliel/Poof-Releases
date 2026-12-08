# What's new in Poof

## v0.9.5 — 2026-12-08

- Maintenance release: no changes you'll notice.

## v0.9.4 — 2026-12-08

- Improved: every section in the sidebar has its own pixel icon, in a small tile, to match Poof's look. The Classic style keeps the standard macOS icons.
- Fixed: a Classic style chosen in Settings now shows right away when Poof opens (before, Poof could open in the Pixel style until you changed something).

## v0.9.3 — 2026-12-01

- Improved: the sidebar shows Poof's pixel wordmark — the broom and POOF, larger and centered — and the Overview greeting no longer repeats the broom.

## v0.9.2 — 2026-12-01

- Fixed: Mac Health in the menu bar now updates right after you clean, and no longer counts what's in the Trash as junk (the Trash has its own row and Empty button).
- Improved: a bigger Poof logo, centered at the top of the sidebar.

## v0.9.1 — 2026-12-01

- Fixed: App Updates refused some properly signed apps (Google Chrome) as "signature isn't valid". Poof now checks updates the way macOS does (Gatekeeper), still only installing a version from the same developer.
- Improved: the progress screen says what is happening — CHECKING and UPDATING for app updates, RUNNING for maintenance, UNINSTALLING, CLEARING — instead of CLEANING everywhere.

## v0.9.0 — 2026-12-01

- New: a launch animation — the broom sweeps the dust away in a poof and POOF is typed. A click skips it, it doesn't play when Poof opens at login, and you can turn it off in Settings → Appearance → Animation at launch.
- New: every section ends with its own little pixel animation — files drop into the bin, an app breaks into pixels, the eye closes, the gear turns… — before the result shows.
- Improved: confirmations say "1 task" / "3 apps" instead of "1 items".

## v0.8.0 — 2026-12-01

- New: App Updates — finds newer versions of your apps from the App Store, the developer's own update feed (Sparkle), Homebrew's public app list and Khalid Khalil's apps, and updates them in one place. Poof only installs a version signed by the same developer, puts the old version in the Trash, and reopens apps that were open. App Store updates open in the App Store; apps from Setapp and Adobe are left to their own updaters.
- Improved: every section fits on the Overview without resizing the window.
- Improved: the Full Disk Access reminder only shows where it matters.

## v0.7.0 — 2026-12-01

- New: Browser Privacy — clear what Safari, Chrome, Edge, Brave, Arc and Vivaldi keep about what you do online: history and the downloads list, cookies and site data, cache, recently closed tabs and Chrome's autofill entries, plus macOS's Recent Items. Each Chrome profile shows up by name. Passwords, bookmarks and extensions are never touched, nothing is selected for you, and Poof asks you to quit a browser before clearing it.

## v0.6.0 — 2026-12-01

- New: Poof in the menu bar — your Mac at a glance: which Mac it is, a Mac Health rating (Excellent, Good, Fair or Needs care) with how much junk there is to clean, live disk, memory and CPU bars, the Trash, and an internet speed test. Quick Clean, Free RAM and Open Poof are one click away.
- New: closing Poof's window keeps it running in the menu bar (and out of the Dock). Turn the icon off, or show free space next to it, in Settings → General.

## v0.5.0 — 2026-12-01

- New: Maintenance — quick fixes for common macOS hiccups: rebuild Launch Services (“Open With” duplicates), reset Quick Look previews, clear font caches, flush DNS, free up RAM, reindex Spotlight and delete local Time Machine snapshots. Tasks that need your password share one macOS prompt; Poof never sees the password. Snapshots macOS keeps for system updates are never touched.

## v0.4.0 — 2026-12-01

- New: Login Items — see the apps that open when you log in and the background agents apps leave running, and remove the ones you don't need. Removing a login item keeps the app; a background agent is stopped and its file goes to the Trash. Leftovers whose app is gone are flagged.
- Improved: sections without file sizes show how many items you're removing instead.

## v0.3.0 — 2026-12-01

- New: Similar Images — finds photos that look almost the same (burst shots, edits, resized copies) in your folders, shows them side by side with real thumbnails, and keeps the biggest one. Nothing is selected for you. Your Photos library is not touched.
- Improved: image files in results now show a thumbnail, with a button to open them.

## v0.2.1 — 2026-12-01

- Fixed: Poof could keep saying it was up to date after a new version came out. Update checks now always ask GitHub directly. If you're on 0.1.0 or 0.2.0 and Poof says it's up to date, download this version once by hand; later versions will arrive on their own.

## v0.2.0 — 2026-12-01

- New: Duplicates — finds identical copies of the same file (it compares the contents, not the names) and frees the space they take. The oldest copy of each file is always kept, even if you select them all.

## v0.1.0 — 2026-12-01

First release.

- New: Cleanup — app caches, logs, Xcode build junk, AI tool caches and local AI models, and the Trash.
- New: Uninstaller — removes an app with its leftover files.
- New: Large & Old Files — big files grouped by kind, with when they were last opened.
- New: Space Lens — a map of your disk, folder by folder.
- New: Everything goes to the Trash, and every removal is logged.
- New: Pixel or classic style, your own accent color, open at login.
- New: Automatic updates.
