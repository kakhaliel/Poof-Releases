<p align="center">
  <img src="docs/icon.png" width="160" alt="Poof icon">
</p>

<h1 align="center">Poof</h1>

<p align="center">
  <b>Clutter, gone in a poof.</b><br>
  A small, safe Mac cleaner: junk files, leftover app files, forgotten big files, duplicates, similar photos, browser privacy, login items, maintenance, app updates and a map of your disk.
</p>

<p align="center">
  <a href="https://github.com/kakhaliel/Poof-Releases/releases/latest/download/Poof.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS-22D3EE?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-22D3EE?style=flat-square">
  <img alt="Apple Silicon and Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-22D3EE?style=flat-square">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/kakhaliel/Poof-Releases?style=flat-square&color=22D3EE">
</p>

<p align="center">
  <img src="docs/hero.png" alt="Poof in use">
</p>

## Download

Get **[Poof.dmg](https://github.com/kakhaliel/Poof-Releases/releases/latest/download/Poof.dmg)** (latest version) or pick a version on the [Releases](https://github.com/kakhaliel/Poof-Releases/releases) page.

## Features

### Cleanup
Finds app caches, logs, Xcode build junk, caches from AI tools and downloaded local AI models, and what's waiting in the Trash. You see every item and its size before anything is removed.

<p align="center"><img src="docs/04-cleanup-results.png" alt="Cleanup results"></p>

### Uninstaller
Removes an app together with the files it leaves behind in your Library: caches, preferences, support files and containers. Running apps are marked, and nothing is selected for you.

### Large & Old Files
Lists the files over 50 MB in your home folder, grouped by kind (videos, disk images, archives…), with when each one was last opened.

### Duplicates
Finds identical copies of the same file in different places by comparing their contents, not their names. The oldest copy of each file is kept, and Poof never removes every copy.

<p align="center"><img src="docs/duplicates-results.png" alt="Duplicates"></p>

### Similar Images
Finds photos in your folders that look almost the same — burst shots, edits, resized copies — and shows them side by side. The biggest one of each set is kept, and nothing is selected for you. Your Photos library is not touched.

<p align="center"><img src="docs/similar-results.png" alt="Similar Images"></p>

### Browser Privacy
Clear what your browsers keep about what you do online — history and the downloads list, cookies and site data, cache, recently closed tabs and autofill entries — for Safari, Chrome, Edge, Brave, Arc and Vivaldi (each Chrome profile by name), plus macOS's Recent Items. Passwords, bookmarks and extensions are never touched, and Poof asks you to quit a browser first. Clearing cookies signs you out of websites.

### Login Items
Shows the apps that open when you log in and the background agents apps leave running. Removing a login item keeps the app; a background agent is stopped and its file goes to the Trash. Leftovers whose app is gone are flagged.

<p align="center"><img src="docs/login-items.png" alt="Login Items"></p>

### Maintenance
Quick fixes for common macOS hiccups, each with a line on when it helps: rebuild Launch Services, reset Quick Look, clear font caches, flush DNS, free up RAM, reindex Spotlight and delete local Time Machine snapshots. Tasks that need your password share one macOS prompt — Poof never sees the password. Snapshots macOS keeps for system updates are never touched.

### App Updates
Newer versions of your apps in one place — from the App Store, each developer's update feed, Homebrew's public app list and Khalid Khalil's apps. Poof only installs a version signed by the same developer, moves the old one to the Trash and reopens apps that were open. App Store updates open in the App Store; Setapp and Adobe apps are left to their own updaters.

### Space Lens
A map of your disk, folder by folder. Click a folder to look inside, right-click to reveal it in Finder or move it to the Trash.

<p align="center"><img src="docs/07-spacelens.png" alt="Space Lens"></p>

### In the menu bar
Your Mac at a glance: which Mac it is, a Mac Health rating with how much junk there is to clean, live disk, memory and CPU, the Trash, and an internet speed test (macOS's own test, on Apple's servers). Quick Clean, Free RAM and Open Poof are one click away. Closing Poof's window keeps it running there.

<p align="center"><img src="docs/menu-bar.png" alt="Poof in the menu bar" width="340"></p>

### Safe by design
- Everything goes to the **Trash**, so you can put it back. Only items that are already in the Trash are deleted for good, and Poof asks first.
- Poof never touches anything outside your home folder and Applications.
- Every removed file is written to a log (`~/Library/Logs/Poof/activity.log`).

### Your look
Pixel style or classic macOS style, and your own accent color, in Settings. Poof opens with a little broom-sweep animation, and every section ends with its own pixel animation (both follow macOS's Reduce Motion setting).

<p align="center"><img src="docs/launch-animation.png" alt="The launch animation, frame by frame"></p>

## Install

1. Open `Poof.dmg` and drag **Poof** into **Applications**.
2. Open Poof. The first time, macOS says it can't check the app: click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway**. (Poof is signed ad-hoc, without an Apple Developer ID.)
3. Poof lives in the Dock and in the menu bar (the broom). Settings: **Poof → Settings…** (⌘,).

## Permissions

| Permission | Why |
|---|---|
| Full Disk Access (recommended) | To see the Trash, Mail data and app folders macOS protects. Without it Poof still works, with fewer results. Turn it on in System Settings → Privacy & Security → Full Disk Access. |
| Desktop, Documents, Downloads | To look for large files there. |
| Administrator password (only for some Maintenance tasks) | Asked by macOS itself, once per run. Poof never sees it. |
| Automation → System Events | To list and remove your Login Items. macOS asks the first time you scan them. |

Poof works on your Mac only. It goes online for: checking for its own new versions on GitHub (you can turn it off in Settings → General), App Updates when you scan (it sends app names to the App Store, Homebrew and the developers' update feeds — nothing personal), and the internet speed test when you run it.

## Updates

Poof checks for new versions by itself and installs them in one click (Settings → General → Check for updates automatically, or **Poof → Check for Updates…**).

## Requirements

macOS 14 or newer, Apple Silicon or Intel.

## What's new

See [CHANGELOG.md](CHANGELOG.md).

---

This repository holds releases only; the source code is private.

<p align="center">
  Developed by <a href="https://khalidkhalil.dev">Khalid Khalil</a> · info@khalidkhalil.dev · © 2026 Khalid Khalil
</p>
