# Fold for Windows

[Get the Windows preview](https://giovannicallebaut.com/method/#desktop) · [Latest release](https://github.com/SmurfTurfPawpaw/fold-releases/releases/latest)

Fold keeps your project history across conversations. You can review a proposed edit, see which files it touches and undo a saved change. This repository distributes the desktop app. Development takes place in a private repository.

## Before you install

- The Windows x64 preview is unsigned. Windows can show an unknown publisher warning. Keep your security settings on. If you need a verified publisher, wait for a signed release.
- Download only `FoldDesktop-win-Setup.exe`. Check its SHA-256 against the release notes. The other files are for verification and updates. The source archives contain this guide.
- Use a copy of a project you can restore. This is early software. Keep a backup. No public macOS download is available yet.

## Start with one change

Open a folder and select a small text file containing `before`. Type `replace "before" with "after"`. Review the edit. Apply it, open **Changes** and undo it. You can try this offline.

For a conversation, type a message and choose **Sign in**. In 0.26, Fold can download the official client for the provider you select if it’s missing. Sign in with that provider, check the account and send when ready. Each provider controls access and usage. Relevant project text can go to the provider. Keep secrets out of test projects.

Close Fold normally with chat saving on. Open it again with the same account to return to your saved chat and project. Your draft stays unsent. If the file changed while you were away, review it again before sending.

## Updates and feedback

Installed copies check GitHub for new versions on startup and when you return to Fold, at most once an hour while running. If an update is available, open **Projects and chats** and choose the update at the bottom. Finish unsaved work first.

To [report a problem](https://github.com/SmurfTurfPawpaw/fold-releases/issues/new), include the Fold version, Windows version, steps, expected result and what happened. Reports are public. Use a made-up example. Leave out personal paths, conversations, project files, credentials and security details.
