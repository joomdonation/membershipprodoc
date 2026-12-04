# Documentation site: theme changes and search setup

How to rebuild the customisations of the Membership Pro documentation site
(https://docs.joomdonation.com/membershippro) if they are lost, for example
after a theme update or a fresh Grav install.

Versions these changes were made on:

  Grav 1.7.53.12, Admin plugin 1.10.65, PHP 8.4 (localhost)
  Learn2 theme 1.8.3
  SimpleSearch 2.3.5 (replaced by TNTSearch)


## 1. What is in this folder

The `files` folder holds a copy of every theme file that was changed or added.
Its layout matches `user/themes/learn2/` on the site.

  File                                  Change
  ------------------------------------  -------------------------------------------
  templates/partials/logo.html.twig     Membership Pro logo instead of the Grav logo
  templates/partials/sidebar.html.twig  No "visited" checkmarks, no "Clear History"
  templates/partials/search.html.twig   TNTSearch box with results dropdown
  templates/search.html.twig            Placeholder text on the search results page
  js/learn.js                           Arrow keys do not change page while typing
  css/custom.css                        Vertically centred top bar (new file)


## 2. Restore the theme changes

### Same Learn2 version (1.8.3)

1. Back up the site (Admin: Tools -> Backups).
2. Upload everything inside `files` to `user/themes/learn2/`, keeping the folders.
3. Clear the Grav cache and press Ctrl+F5 in the browser.

Take care: there are two files named `search.html.twig`.

  templates/search.html.twig           the search results page
  templates/partials/search.html.twig  the search box in the sidebar

Each file must keep its own name and folder. Uploading the search box code as
`sidebar.html.twig` makes the whole menu disappear.

### Newer Learn2 version

Do not overwrite the new theme files with these copies, because you would lose
the theme's own updates. Repeat the edits by hand instead.

a) Logo: replace `templates/partials/logo.html.twig` with our copy.
   To change the size, edit `max-width` and `height` in its `style` attribute.
   If you change the text, adjust `textLength` too.

b) Checkmarks: in `templates/partials/sidebar.html.twig`
   - delete the line `<i class="fa fa-check read-icon"></i>`
   - delete the link with `data-clear-history-toggle` (the "Clear History" link)

c) Sidebar search box: in `templates/partials/search.html.twig`
   - put `{% if config.plugins.tntsearch.enabled %}` and the new block (the
     `docs-search` div, its `<style>` and `{% else %}`) above the theme's own code
   - put `{% endif %}` at the end
   Copy the block from our file. If TNTSearch is disabled or missing, the theme's
   original search box is shown.

d) Search results page: `templates/search.html.twig` should contain

       {% include 'partials/tntsearch.html.twig' with { in_page: true, placeholder: "Search Documentation" }%}

e) Arrow keys: in `js/learn.js`, add this at the start of the
   `jQuery(document).keydown(function(e) {` handler:

       // leave the arrow keys alone while typing, or when used as a browser shortcut
       if (jQuery(e.target).is('input, textarea, select, [contenteditable="true"]') || e.altKey || e.ctrlKey || e.metaKey || e.shiftKey) {
         return;
       }

f) Top bar: copy `css/custom.css`. The theme already loads a file with this name.
   If the new version ships its own `custom.css`, add our rules to the end of it.


## 3. Set up the search plugin (TNTSearch)

### Server requirements

PHP needs these extensions: `pdo`, `pdo_sqlite`, `sqlite3`. The plugin's
documentation also lists `pdo_mysql`, although no MySQL database is used.

To check them: Admin -> Configuration -> Info tab, then search the page for each
name. If one is missing, enable it in the hosting control panel or ask the host.

On a Windows localhost, remove the `;` in front of these lines in `php.ini`,
then restart the web server:

    extension=pdo_sqlite
    extension=sqlite3

### Install

1. Back up the site.
2. Admin -> Plugins -> Add, search for "TNT Search", click Install.
   Or from the Grav root folder:  php bin/gpm install tntsearch
3. Open the plugin settings. Keep it enabled. The theme relies on these
   defaults: Search route `/search`, Query route `/s`, built-in CSS, JS and
   search page all on.
4. Click Index Content.
   Or from the Grav root folder:  php bin/plugin tntsearch index
5. Make sure the theme files from section 2 are in place.
6. Admin -> Plugins: disable SimpleSearch.
7. Clear the Grav cache.

Do steps 5 and 6 close together. SimpleSearch also uses `/search`, so while it is
enabled the results page shows "found 0 results". With SimpleSearch disabled and
the old search box still in the theme, the sidebar search does nothing.

### Keep the index up to date

If new or edited text does not show up in search, click Index Content again.
The plugin also has a scheduled reindex, off by default, which needs the Grav
scheduler to be set up on the server.


## 4. Hide the "edit this page" link

This is a setting, not a theme file.

1. Admin -> Themes -> Learn2.
2. Set GitHub Position to Off and save.
3. Clear the Grav cache.

It is stored in `user/config/themes/learn2.yaml`. A host-specific file, such as
`user/localhost/config/themes/learn2.yaml`, overrides it on that host, so set
`position: 'off'` there too if the link still shows.


## 5. Test checklist

  [ ] The sidebar shows the Membership Pro logo
  [ ] The menu is shown, with no checkmarks and no "Clear History"
  [ ] Typing "coupon" in the sidebar box opens a dropdown with results
  [ ] Pressing Enter opens /search with a list of results
  [ ] Left and right arrows only move the cursor while typing in the box
  [ ] On a phone, the menu opens and the search placeholder is readable
  [ ] Breadcrumbs are vertically centred in the grey top bar
  [ ] No "edit this page" link is shown


## 6. If something breaks

  Symptom                          Likely cause
  -------------------------------  --------------------------------------------------
  Menu has disappeared             Wrong content in templates/partials/sidebar.html.twig
  Old search box still shown       TNTSearch disabled, or partials/search.html.twig
                                   not uploaded
  /search shows 0 results          SimpleSearch is still enabled, or content not indexed
  Sidebar search does nothing      SimpleSearch disabled but the old search box is
                                   still in the theme
  A change does not appear         Clear the Grav cache and press Ctrl+F5
