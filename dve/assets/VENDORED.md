# Vendored third-party assets

These files are served by Dash from this folder instead of a CDN, so that the
app makes no external requests (strict Content-Security-Policy). They are
unmodified copies of upstream release files.

| File | Source | sha256 |
|---|---|---|
| `bootstrap-5.1.0.min.css` | npm `bootstrap@5.1.0`, `dist/css/bootstrap.min.css` (same file as `dbc.themes.BOOTSTRAP` for dash-bootstrap-components 1.0.0b3) | `cfc391e34328c09f0680ae8ff3d63e86224ae7e71c973147ccb84540b2fdd9b8` |
| `plotly-locale-fr-2.4.2.js` | npm `plotly.js@2.4.2`, `dist/plotly-locale-fr.js` | `16daa3b3fd225b9a88c8d6f63c79b71e7d9d4295fa77da3344c5cf1888673d26` |

Keep these in step with the bundled libraries:

- The Plotly locale must match the plotly.js version bundled by `dash`
  (dash 2.0.0 bundles plotly.js 2.4.2; check the header of
  `dash/dcc/plotly.min.js`). Replace it when upgrading `dash`.
- The Bootstrap CSS must match the Bootstrap version expected by
  `dash-bootstrap-components` (see `dash_bootstrap_components.themes.BOOTSTRAP`).
  Replace it when upgrading `dash-bootstrap-components`.

Load order: Dash includes the CSS files at the top level of this folder in
alphabetical order, so `bootstrap-*.css` loads before `style.css` and our
overrides still win. Keep the vendored files at the top level, not in a
subfolder, because Dash loads subfolders after top-level files.
