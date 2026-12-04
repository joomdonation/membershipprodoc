---
title: 'Fix Error Deleting Inaccessible File'
visible: true
---

An update of Membership Pro fails with a "Failed deleting inaccessible file" error. This is a Joomla issue, not a Membership Pro bug.

## Symptom

The update stops with a message like this:

> Joomla\Filesystem\File::delete: Failed deleting inaccessible file autoload.php

## Cause

A change in the Joomla 3.9 filesystem API makes Joomla refuse to delete files whose permissions it cannot check. See [Joomla issue 23504](https://github.com/joomla/joomla-cms/issues/23504) for details.

## Fix

>>>>>> This changes a Joomla core file. Make a backup first. A Joomla update can overwrite your change, and you can then revert it after the Membership Pro update.

1. Open `libraries/vendor/joomla/filesystem/src/File.php`.
2. Find this line:

   ```php
   if (!Path::canChmod($file))
   ```

3. Change it to:

   ```php
   if (!Path::canChmod($file) && false)
   ```

4. Run the update again.
5. After the update succeeds, restore the original line.
