# Backup folder problems

Project Binder checks that it can **write** to your chosen backup folder before enabling auto backup. If that check fails, pick another folder.

## What to try

### 1. Use a local folder you own

Folders under **Documents**, **Desktop**, or a dedicated folder like `Documents/Project Binder Backups` usually work. Avoid system folders and other users’ home directories.

### 2. Cloud storage (Google Drive, iCloud, OneDrive, Dropbox)

Cloud folders are fine **if** they are writable right now:

- Make sure the folder is **available offline** / fully downloaded (not “online only”).
- Check your cloud account has **free space**.
- Wait until the sync client is connected, then choose the folder again in Project Binder.

### 3. External or network drives

If the drive was unplugged or the network share is offline, reconnect it and choose the folder again (or pick a local folder until the drive is back).

### 4. Free up disk space

A full disk (or a full cloud quota) can block backups. Free some space, then try again.

### 5. Folder permissions

Confirm your account can create files in that folder (Finder **Get Info** / Windows **Properties** → Security). If you can’t create a test file there yourself, Project Binder won’t be able to either.

## After fixing

In Project Binder, open **Settings → Data**, enable backup if needed, and **Browse** to select the folder again.

## Still stuck?

[Submit feedback](https://projectbinder.app/feedback) with the error text from Settings (under “Last backup”) if shown.
