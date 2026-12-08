<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-light.png">
    <img src="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-light.png" width="100" height="100" alt="CapyWatcher logo">
  </picture>

  <h1>CapyWatcher: who created this file?</h1>

  <p><strong>Right-click a new file in Windows and see which program created it, and which AI agent started that program.</strong></p>

  <p><a href="https://apps.microsoft.com/detail/xpdn41dl68vztm"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/en-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/en-dark.svg">
    <img src="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/en-dark.svg" height="48" alt="Download from the Microsoft Store">
  </picture></a></p>

  <p><a href="https://apps.microsoft.com/detail/xpdn41dl68vztm">Get it from the Microsoft Store</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/">Official CapyWatcher website</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/en/download">Download the free trial</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/en/pricing">See pricing</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/en/release-notes">Read the release notes</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/en/docs">Read the user guide</a></p>

  <p>Windows 11, or Windows 10 version 1803 or later, 64-bit (x64). Free for 7 days, with no card and no email.</p>

  <p>Latest version: <strong>1.2.0</strong>, released December 4, 2026.</p>

  <p>
    <a href="https://x.com/CapyWatcherApp"><img src="https://img.shields.io/badge/X-CapyWatcherApp-000000?style=flat-square&logo=x&logoColor=white" alt="Follow @CapyWatcherApp on X"></a>
    &nbsp;
    <a href="https://capywatcher.com/en/release-notes/rss.xml"><img src="https://img.shields.io/badge/RSS-capywatcher.com-FF7A1A?style=flat-square&logo=rss&logoColor=white" alt="Release notes RSS feed"></a>
    &nbsp;
    <a href="mailto:support@capywatcher.com"><img src="https://img.shields.io/badge/Email-support%40capywatcher.com-30363D?style=flat-square&logo=maildotru&logoColor=white" alt="Email support@capywatcher.com"></a>
  </p>

  <p>English &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.it.md">Italiano</a> &nbsp;·&nbsp; <a href="README.pl.md">Polski</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="README.zh-TW.md">繁體中文</a></p>
</div>

![The right-click answer names the program that created a new file, with the user and the time.](images/en/answer.png)

## What it's for

Windows doesn't keep a record of which program created a file, and most tools only see what happens while you watch them. CapyWatcher runs in the background and records every new file in the folders you choose: the program that created it, the program that started that one, the user and the time. When a file turns up and you wonder where it came from, the answer is already there.

It's made for people who run AI coding agents such as Claude Code, Codex or Cursor, for Windows power users with mystery files, and for anyone who wants to know which installer, game, download or script put a file on their computer.

## Features

### The right-click answer

Right-click a file in File Explorer (on Windows 11, under Show more options) and select CapyWatcher: who created this file? A small window shows which program created it, when, for which user, and the chain of programs that started it. You can also look up a file from inside the app, or drop files and folders on its window.

### The Explorer submenu

Right-click a file, folder or drive, USB and network drives too, for the CapyWatcher submenu: show it in History, track or stop tracking it, lock or unlock a folder and turn its delete alerts or edit alerts on or off.

### What’s using this file

Right-click a file or folder to see each program using it, with its icon, name and user. Close a program from there, or stop it if it doesn’t close. In a folder, the app checks the first 5,000 files.

### History by program

Start from a program and see every file it created. Search file paths, programs and users, and filter by program, parent process, user and time range, with a count next to each one. Hide a process that creates files all day, with Undo, and save the filtered rows as a CSV file. Files that were removed show in muted text, and Hide removed hides them. Select several rows to copy their paths. For a file a program changed, the Changed by column shows the last program that changed it, its user and the time.

![History filtered by one program: every new file it created in your tracked folders, with search and CSV export.](images/en/history.png)

### What your AI agent wrote

A file written by `cargo.exe` or `node.exe` also names the program that started it, such as `claude.exe`. So you can see what your AI agent wrote and where. Like `git blame`, for new files.

### Several files and renames

Select several files, right-click, and see each one's program. A download renamed when it finishes still names the browser that saved it.

### Only the folders you choose

Choose the folders to track, on any drive in your computer, a USB drive or pendrive, or a network drive or share you add. A drive that isn't connected keeps its setting until it's back. Tracked folders also shows how many files were created and deleted in each one: today, over 7 or 30 days, or since tracking began.

### Locks, delete alerts and edit alerts

Each tracked folder has its own lock and its own bell, and you can use either one or both. Lock a tracked folder, and nothing can delete, move or rename its files until you unlock it. A program running as administrator can remove the lock, and CapyWatcher puts it back within 2 seconds and tells you. Turn on delete alerts from a tracked folder’s bell, and a Windows notification names the program, the first files it deleted and how many more, with buttons to lock the folder or stop the program. Turn on edit alerts from the same bell, and a notification names the program and the files it changed. Mute a program you trust in that folder, or stop it.

### A history you control

Choose how long history is kept, how big it can get, what happens at the limit and which folder it's saved in. Delete it all whenever you like.

### Quiet in the tray

The app starts with Windows in the notification area, next to the clock. Windows notifications tell you when an update is ready and when history is almost full, and new versions can install by themselves.

### For the way you work

Light and dark themes, and Windows High Contrast. Every view works from the keyboard and with a screen reader, and follows Windows' Text size setting up to 225%. Save your settings to a file and load them on another computer.

### Light on your computer

The background service uses about 8 MB of memory. The app uses about 4 MB and almost no CPU hidden in the tray, 23 MB minimized and 50 to 90 MB with its window open. The service stays close to 0% CPU at rest and about 1% even while thousands of files are written each second. Measured in Task Manager on Windows 11 with 12 cores.

### In 9 languages

English, German, Spanish, French, Italian, Polish, Portuguese (Brazil), Japanese and Traditional Chinese. The app uses your Windows language when it has it.

## Privacy

The history stays on your computer, and the service that watches your folders has no network access. It's encrypted there, so other programs can't read it, and a copy can't be opened on any other computer, even one with CapyWatcher and a valid license. There's no account and no analytics. Two checks go online, to the app's own server: the license check and the update check. They never send your files, your history or your computer's name.

[Read the privacy policy](https://capywatcher.com/en/privacy)

## The honest limits

- It records new files from the moment you install it, so it can't tell you about older ones.
- History records files created or renamed in the folders you track. It shows when a recorded file is removed, but not which program removed it. For a changed file, it shows the last program that changed it, not what changed inside.
- On a network drive or share, it records only what programs on your computer do.
- It records which program created a file. A locked folder refuses deletes, moves and renames, not new files.

## Price

Try every feature free for 7 days, with no card and no email. Then pay once: $49 for up to 3 computers, or from $13.30 a computer with the Flexible plan. To install on many computers, put the key in the install command, as the [download page](https://capywatcher.com/en/download#it) shows, and each computer activates it by itself.

Prices are in US dollars. Tax may be added at checkout, depending on where you live.

[See pricing](https://capywatcher.com/en/pricing)

## About this repository

CapyWatcher is closed source, so this repository holds its product page, not its code.

All rights reserved. The [terms of use](https://capywatcher.com/en/terms#ip) say what you may do with the app.

## Blog

- Blog: [capywatcher.com/en/blog](https://capywatcher.com/en/blog), with an [RSS feed](https://capywatcher.com/en/blog/rss.xml)

## Made by Admiral Capy

[Follow @AdmiralCapy on X](https://x.com/AdmiralCapy) · [Read about the maker](https://capywatcher.com/en/about)
