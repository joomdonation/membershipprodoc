# Membership Pro Documentation — Writing Guide

This repository is the user documentation for **Membership Pro** (Joomla component `com_osmembership`), published with Grav at https://docs.joomdonation.com/membershippro.
Source code of the extension: `D:\www\membershippro` (read-only reference — never edit it).

## Reader
Joomla **site builders and site administrators**. They know Joomla (menus, modules, plugins, user groups, scheduled tasks) but not PHP or the extension's internals. A page must let them understand what a feature does, decide whether they need it, and set it up correctly.
Exception: `13.developer-documentation` is for developers; keep its technical tone, only fix accuracy and English.

## Accuracy first
- Every setting name, menu path, default value, option list and behaviour must match the source code. Trace it; don't guess.
- Use the UI label the admin actually sees: find the language key in the form/template, then its text in
  `com_osmembership/admin/languages/en-GB/*.ini` (site labels: `com_osmembership/site/languages/en-GB/`; plugins: their own `language` folder or `.ini`).
- If the doc describes something the code no longer has, remove it. If the code has a useful option the doc misses, add it.
- If you cannot confirm a claim from the code (pricing, support policy, external service behaviour, version history), keep it as written unless clearly wrong, and list it in your report.
- Do not invent version numbers ("Since version x.y") — keep existing ones, don't add new ones.

## Style (model: `D:\www\eventsbookingdoc\07.registrants-management`)
- Plain, direct English. Second person ("you"), present tense, active voice. Short sentences.
- Start each page with 1–3 sentences: what the feature is and why you'd use it. No "In this article…".
- Then task-oriented sections with `##` / `###` headings: e.g. "How It Works", "Set Up …", "Settings", "Tips", "Troubleshooting".
- Numbered lists for steps; bullets for options. Settings written as: `- **Setting Label**: what it does. Default **X**. When/why to change it.`
- Tables for status values, option comparisons, or tag lists.
- UI labels, buttons, menu items in **bold**. Menu paths: **Membership Pro -> Configuration**, **System -> Plugins** (use `->`).
- Explain consequences and gotchas a site builder would hit (emails sent, records affected, what depends on what plugin being enabled).
- Prefer a short concrete example over abstract description.
- Don't pad. A short page that's complete is better than a long one. Remove repetition and marketing tone.
- Grav notices are allowed: `>>>>> ` (note/tip), `>>>>>> ` (warning) at line start.
- Code, tags and file paths in backticks; email/invoice tags like `[FIRST_NAME]` in backticks.

## Grav format rules (must keep the site working)
- Keep the file name (`docs.md`, `default.md`, `chapter.md`) and folder slugs. **Never change a folder's slug or move it** — URLs are built from them. The number prefix only sets the page order and is not part of the URL; change it only when asked to reorder pages.
- Keep front matter keys. Keep `title` unless it is wrong. `media_order` must list exactly the media files that remain in the folder.
- Internal links: `/chapter-slug/page-slug` where slug = folder name without the number prefix, e.g. `/basic-setup/payment-plugins`, `/frontend-items/user-profile`. Convert full `https://docs.joomdonation.com/membershippro/...` links to this form. Verify the target folder exists.
- Images: keep existing image references (`![alt](file.png "title")`) near the text they illustrate; give them a meaningful alt text. You cannot create screenshots — if one is clearly outdated or wrong for the page, keep it and list it in your report.
- Leftover files that clearly belong to another page (e.g. SMS plugin zips on an unrelated page) and are not referenced in the text: delete them and fix `media_order`.
- `chapter.md` / chapter `docs.md` index pages: keep the "In This Chapter" style link list in sync with the child pages.

## Scope rules for review agents
- Edit only the files in your assigned folders. Do not commit. Do not touch the source repo.
- Write your report to `.review/reports/<batch-id>.md` (format in `.review/README.md`).
