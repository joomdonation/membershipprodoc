---
title: 'Membership Pro Clean Email Logs'
taxonomy:
    category:
        - docs
media_order: clean_email_logs.png
---

>>> The **System - Membership Pro Clean Email Logs** plugin was removed in version 4.2.1 and is no longer part of Membership Pro. Use the **Membership Pro - Clean Emails Log** scheduled task instead. See [Clean Emails Log](/scheduled-tasks/clean-emails-log).

## What It Did

The plugin deleted emails older than a number of days from the Membership Pro emails log. This is useful if you enable the **Log Emails** option in Membership Pro, because the log grows over time.

The scheduled task does the same. Set **Days to delete emails log after it is sent** to keep emails for a shorter or longer time. Follow the [scheduled task page](/scheduled-tasks/clean-emails-log) to set it up.

![Clean emails log settings](clean_email_logs.png "clean_email_logs")
