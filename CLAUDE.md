# CLAUDE.md

Notes for working on this repo: a fork of TabCSS / BootstrapTableau, hosted at
`https://alzainammar-waseel.github.io/BootstrapTableau/main.html`.

## What it is

A Tableau dashboard extension that styles dashboard objects with Bootstrap 5 classes.
You rename an object in Tableau's Item hierarchy to `Name|classes`, for example
`BarChart|border rounded-10 shadow bg-hex-1e3a8a`. The extension fills the whole
dashboard, sits at the back, and draws a `<div>` with the same position and size as
each object, carrying those classes. Click-through is turned on, so clicks reach the
dashboard. Everything is redrawn on `DashboardLayoutChanged`.

## Files

- `main.html`: an empty page that loads jQuery, Bootstrap, the Tableau Extensions
  API, `index.js` and `main.css`.
- `src/js/index.js`: all of the logic.
- `src/css/main.css`: extra classes on top of Bootstrap 5.0.2
  (`src/css/bootstrap.min.css`). It also forces `body` to be transparent.
- `tabcss.trex`: the manifest Tableau loads. Its `<url>` points at the GitHub Pages address above.
- `TabCSS Demo.twbx`: a sample workbook. `assets/`: README screenshots.

There is no build step and no test suite. `package.json` has an `npm start`
(http-server on port 8766), but Node isn't installed on this machine. To test locally,
run `python -m http.server 8766` from the repo root, then load a copy of the `.trex`
whose `<url>` is `http://localhost:8766/main.html`. Tableau allows plain http only for localhost.

## How `index.js` works

- `init()` clears `body`, turns on click-through, then calls `render(obj)` for each
  `dashboard.objects` entry. This includes the extension's own object.
- `render(obj)` splits `obj.name` on `|`. The first part becomes the div id and the rest becomes classes.
- `getMarginFromObjClasses()` reads `margin-N`, `margin-V-H`, `margin-T-H-B` and
  `margin-T-R-B-L`, and shrinks or offsets the div. This stands in for Tableau's outer
  padding, which the API doesn't expose.
- `getHexColorsFromObjClasses()` reads `bg-hex-XXXXXX` (background-color) and
  `border-hex-XXXXXX` (border-color). It accepts 3, 4, 6 or 8 hex digits, ignores
  invalid codes, and the last class of each kind wins. The colours are applied inline
  with `style.setProperty(prop, value, 'important')`, because Bootstrap sets colours
  with `!important` (`.border{border:1px solid #dee2e6!important}`) and would otherwise win.
- Divs are drawn in the order Tableau returns objects, which is creation order, not
  hierarchy order. Users fix stacking with `z-1` to `z-15`.

## Adding styles

- Fixed classes, such as a named brand colour, go in `src/css/main.css`. Use
  `!important` if they need to beat Bootstrap.
- Classes that carry a value in the name go in `index.js`, following the margin and hex helpers.
- Update the README's "Extended Bootstrap Classes" section when adding classes.

## Changes made in this fork

- **Hex colour classes** (`bg-hex-`, `border-hex-`): commit 588aae3.
- **Tried, then removed: the extension's own object as the page background**
  (81da13a, reverted in 6daa4ed). It used `tableau.extensions.dashboardObjectId` to
  find the extension's own object and drew it full-page, underneath everything else.
  It was meant to cover up the white background on Desktop. It was removed because
  Tableau Server already draws the extension see-through. Don't add it back.
- `tabcss.trex` `<url>` now points at this fork's GitHub Pages address.

## Known behaviour

- **White background on Tableau Desktop.** When the extension loads from an outside
  address, Desktop draws a white background behind it, which hides the dashboard
  colour. This happens with this fork and with the original author's GitHub Pages
  address. The Tableau Exchange copy is transparent; it loads from
  `extensions.tableauusercontent.com/sandbox/tabcss/main.html`, Tableau's own
  sandboxed hosting. **Tableau Server draws it transparent**, so published dashboards
  look right. It can't be fixed from the page.
- **Blank page in a browser is normal.** Outside Tableau, `initializeAsync()` fails,
  `Broken` is logged to the console, and nothing is drawn.
- Tableau Desktop logs are in `C:\Users\alzainam\My Tableau Repository\Logs`
  (`log.txt`, `log_1.txt`).

## Deployment

- **Hosting:** GitHub Pages serves `main` from the repo root, so every push to `main`
  is live in every dashboard within minutes. Recommended: have Pages serve a `release`
  branch, and merge into it only after testing. GitHub Pages on a free account needs a
  public repo.
- **Network access:** viewers' browsers load the page directly. If github.io is blocked
  on the company network, dashboards go blank. In that case, host the static files on
  an internal HTTPS server and update `<url>` and the safe list.
- **Tableau Server or Cloud (site admin):** Settings → Extensions. Allow extensions on
  the site, then under *Enable Specific Extensions* add the exact `<url>`, with
  **Prompt user: No** (this hides the "allow extension" pop-up) and **Full data access: No**.
  The extension only reads object names and positions, never data. Since 2019.4,
  extensions at outside addresses only run on Server if they're on this safe list.
- **Tableau Desktop:** there's no documented way to trust one extension without the
  prompt. The installer and registry only offer `DISABLEEXTENSIONS` and
  `DISABLENETWORKEXTENSIONS`, which turn extensions off. Authors click **Allow**.
- **Recommended:** give `tabcss.trex` its own `id` (for example
  `com.extensions.tabcss-custom`), name and author, so it isn't confused with the
  Exchange copy (`com.extensions.tabcss`).
- Docs: [Manage extensions in Tableau Server](https://help.tableau.com/current/server/en-us/dashboard_extensions_server.htm),
  [Extension security](https://help.tableau.com/current/server/en-gb/security_extensions.htm).

## Testing a change

1. Push the change, then wait for GitHub Pages to update. Check that
   `https://alzainammar-waseel.github.io/BootstrapTableau/src/js/index.js` shows the new code.
2. In Tableau, use **Reload** in the extension object's menu, or reopen the workbook.
3. Rename an object to `Test|border border-hex-ff0000 bg-hex-1e3a8a`. You should see
   a navy box with a red border behind it.
