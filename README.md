# Fold for Windows

[Get the Windows preview](https://giovannicallebaut.com/method/#desktop) · [Latest release](https://github.com/SmurfTurfPawpaw/fold-releases/releases/latest)

Fold keeps your project history across conversations. You can review a proposed edit, see which files it touches and undo a saved change. This repository distributes the desktop app. Development takes place in a private repository.

## Before you install

- The Windows x64 preview is unsigned. Windows can show an unknown publisher warning. Keep your security settings on. If you need a verified publisher, wait for a signed release.
- Download only `FoldDesktop-win-Setup.exe`. Check its SHA-256 against the release notes. The other files are for verification and updates. The source archives contain this guide.
- Use a copy of a project you can restore. This is early software. Keep a backup. No public macOS download is available yet.

## Start with one change

Open a folder and select a small text file containing `before`. Type `replace "before" with "after"`. Review the edit. Apply it, open **Changes** and undo it. You can try this offline.

In **Settings**, choose a model, check your account and select the context you want to share. For ChatGPT or Claude Code, install the provider's own client and use its sign-in flow. Access and usage depend on your own plan. A request can send relevant project text to the provider. Keep secrets out of test projects. You can pin folders, edit project goals and choose a different login.

## Updates and feedback

Installed copies check GitHub for new versions on startup and when you return to Fold, at most once an hour while running. If an update is available, open **Projects and chats** and choose the update at the bottom. Finish unsaved work first.

To [report a problem](https://github.com/SmurfTurfPawpaw/fold-releases/issues/new), include the Fold version, Windows version, steps, expected result and what happened. Reports are public. Use a made-up example. Leave out personal paths, conversations, project files, credentials and security details.
