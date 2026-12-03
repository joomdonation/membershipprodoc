---
title: 'Conflict With Helix Template Framework'
published: true
---

Templates built on the Helix Template Framework from JoomShaper can break parts of the Membership Pro frontend on Joomla 4 sites.

## Symptoms and Fixes

### Toolbar buttons for frontend management do not work

**Cause:** a bug in the framework. JoomShaper has not fixed it.

**Fix:** apply the workaround described in [this Helix Ultimate issue comment](https://github.com/JoomShaper/helix-ultimate/issues/243#issuecomment-976231375).

### Editing a subscription record on the frontend does not work

**Cause:** the template overrides the Joomla **User** form field, and the override has a bug.

**Fix:** delete the override file `PATH_TO_TEMPLATE/html/layouts/joomla/form/field/user.php`.

### The date picker always shows the time and causes a parse error

**Cause:** the template overrides the Joomla **Calendar** form field, and the override has a bug.

**Fix:** delete the override file `PATH_TO_TEMPLATE/html/layouts/joomla/form/field/calendar.php`.

>>>>> Replace `PATH_TO_TEMPLATE` with the folder of your template, for example `templates/your_template`. Back up a file before you delete it.
