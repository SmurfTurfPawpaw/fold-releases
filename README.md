# Fold for Windows

[Get the Windows preview](https://giovannicallebaut.com/method/#desktop) · [Latest release](https://github.com/SmurfTurfPawpaw/fold-releases/releases/latest)

Fold keeps your work together across chats. You can compare a proposed edit with the saved version, decide what to keep and return to the same project after an update. This repository distributes the desktop app. Development takes place in a private repository.

## Before you install

- The Windows x64 preview is unsigned. Windows can show an unknown publisher warning. Keep your security settings on. If you need a verified publisher, wait for a signed release.
- Download only `FoldDesktop-win-Setup.exe`. Check its SHA-256 against the release notes. The other files are for verification and updates. The source archives contain this guide.
- Use a copy of a project you can restore. Keep a backup. There is no public macOS download yet.

## Start a project

In **Make Fold yours**, choose ChatGPT, Claude Code or both. Fold can download the official client you choose. Check the account before you send your first message. You can also skip sign-in to work locally.

Choose **Link here** only if the two providers may use the same project and selected context. For separate work, use **Settings → Accounts → Separate workspace**. Your subscriptions keep their own limits.

Open a folder and describe a small change. For an HTML file, use **Preview** to compare **Saved** with **Proposed**. Scripts are off in the preview. Review the changes before saving and try the result in a browser you trust.

## Choose what Fold can use

**Settings → Connected apps** lists services Fold can read. Expand Gmail to choose individual inboxes. Enabled services can supply timely suggestions and relevant excerpts for the model. Turn off **Show timely updates** to stop automatic lookups. Keep secrets out of your project and check which account will receive it.

## Updates and feedback

Save pending edits, finish reviews and remove attachments. Open **Settings** and choose **Check for updates**. When ready, choose the update at the bottom of **Projects and chats**. Reconnect the original account if asked. With chat saving on, your saved conversation and unsent draft can reopen together.

To [report a problem](https://github.com/SmurfTurfPawpaw/fold-releases/issues/new), include the Fold version, Windows version, steps, expected result and what happened. Reports are public. Use a made-up example. Leave out personal paths, conversations, project files, credentials and security details.
