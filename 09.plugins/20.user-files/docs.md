---
title: 'Membership Pro - User Files'
taxonomy:
    category:
        - docs
published: true
media_order: user-files.png
---

This plugin lets you give individual users files to download, such as a personal contract or a report. The files appear on a **My Files** tab in the user's [profile](/frontend-items/user-profile).

## Set Up

1. Go to **System -> Plugins**, find **Membership Pro - User Files** and enable it.
2. Upload the user's files, for example by FTP, to one of these folders:
   - `media/com_osmembership/userfiles/[userid]`
   - `media/com_osmembership/userfiles/[username]`

   Replace `[userid]` with the user's ID, or `[username]` with their username. Create the folder if it does not exist. The ID folder is used first when both exist.

![My Files tab](user-files.png "user-files")

## Settings

- **Short Files Direction**: sorts the files by file name in **ASC** or **DESC** order. Default **ASC**.

## Notes

- The tab lists the files with their size and a download link. Only the logged-in user can download files from their own folder.
- Files in sub-folders are not listed.
