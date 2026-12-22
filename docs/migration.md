[Back to the README](../README.md)

# Coming from pyppeteer-snap

Install playwright-snap and Chromium as shown in [Installation](usage.md#installation), then change the import:

```diff
-from pyppesnap import get_image_snapshot_by_url, get_pdf_snapshot_by_url
+from playsnap import get_image_snapshot_by_url, get_pdf_snapshot_by_url
```

The functions take the same arguments, use the same defaults (a 1600 × 900 window, 30 s to load, 120 s
per snapshot) and return the same types: a PNG as base64 `str`, a PDF as base64 `bytes`, `None` when
the snapshot failed. `from pyppesnap.snapshot import …` becomes `from playsnap.snapshot import …`.
The command line tool keeps its options and its output; only its name changes from `pyppesnap` to
`playwright-snap`.

What is different, and why:

| pyppeteer-snap | playwright-snap | Why |
|---|---|---|
| `pip install PyppeSnap`, `import pyppesnap` | `pip install playwright-snap`, `import playsnap` | An import name that starts with `playwright` would make Playwright mistake this package's code for its own |
| Downloads Chromium on the first snapshot | `python -m playwright install chromium`, once | No surprise 100–200 MB download in the middle of a request, and the browser matches your Playwright version |
| Prints the reason for a failure to stdout | Logs it (logger `playsnap`, stderr by default) | It cannot end up in data you pipe somewhere, and you can silence or redirect it |
| Time limits are module constants (`pyppesnap.snapshot.NAVIGATION_TIMEOUT`) | Fields of `SnapshotOptions`, passed to `snap_png()` / `snap_pdf()` | No global state to patch; each call says what it wants |
| Any error returns `None` | Invalid arguments (`width=0`) raise `ValueError` | A bug in the calling code should not look like a page that failed to load |
| Python 3.7–3.14 | Python 3.10–3.14 | Playwright needs Python 3.10 or newer |
| `pyppesnap` command, errors on stdout | `playwright-snap` command, errors on stderr | Same reason as the logging |

The pyppeteer-specific helpers that were never in its README (`get_snapshot_by_url()` with a capture
function that receives a pyppeteer `Page`, `shot_with_image()`, `launch_ptppeteer_with_url()`) have no
counterpart: use `SnapSession` for anything beyond the two snapshot types.
