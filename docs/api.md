[Back to the README](../README.md)

# API reference

Everything below is imported from `playsnap`.

## Functions

| Function | Returns | When it fails |
|---|---|---|
| `get_image_snapshot_by_url(url, width=1600, height=900, is_mobile=False)` | PNG as base64 `str` | logs why, returns `None` |
| `get_pdf_snapshot_by_url(url, width=1600, height=900, is_mobile=False)` | PDF as base64 `bytes` | logs why, returns `None` |
| `snap_png(url, options=None)` | PNG `bytes` | raises `SnapshotError` |
| `snap_pdf(url, options=None)` | PDF `bytes` | raises `SnapshotError` |

The PNG is what fits in the browser window. The PDF is the whole page, laid out as wide as the window,
on one sheet as long as the page (with the page's print styles, as when you print it).

- `url` needs its scheme: `https://example.com`, not `example.com`.
- The first two are pyppeteer-snap's functions, kept exactly as they were. They log the reason for a
  failure to the `playsnap` logger, which Python shows on stderr unless you set up logging.
- Each call starts its own Chromium and closes it again, also when something goes wrong.
- They are synchronous and also work where an event loop is already running, such as a Jupyter
  notebook. In async code, use [`SnapSession`](#snapsession) instead.

## SnapshotOptions

All settings live in one frozen dataclass. Sizes are CSS pixels, times are seconds, and every number must
be greater than 0 (you get a `ValueError` right away otherwise).

| Option | Default | What it does |
|---|---|---|
| `width` | `1600` | width of the browser window; the PNG and the PDF are this wide |
| `height` | `900` | height of the browser window; the PNG is this high |
| `is_mobile` | `False` | lay the page out like a phone browser, honouring its `<meta name="viewport">` |
| `device_scale_factor` | `1` | image pixels per CSS pixel; `2` gives a retina-sharp PNG twice the size |
| `wait_until` | `"load"` | when the page counts as loaded: `"load"`, `"domcontentloaded"`, `"networkidle"` or `"commit"` |
| `navigation_timeout` | `30` | how long the page may take to load |
| `snapshot_timeout` | `120` | how long one whole snapshot may take, starting Chromium included |

`wait_until="networkidle"` helps with pages that keep loading content after the load event.

## SnapSession

For async code, or many pages in a row: one Chromium for all snapshots, which is quicker than starting
one per page.

```python
import asyncio
from playsnap import SnapSession, SnapshotOptions

async def main():
    async with SnapSession() as session:
        png = await session.png("https://example.com")
        pdf = await session.pdf("https://example.com", SnapshotOptions(width=800))
    print(len(png), len(pdf))

asyncio.run(main())
```

`session.png(url, options=None)` and `session.pdf(url, options=None)` return `bytes` and raise like
`snap_png()`. Each snapshot opens the page in a fresh browser context, so cookies and storage never carry
over from one page to the next. Chromium closes when the `async with` block ends.

## Errors

Every failure is a `SnapshotError`, and `str(error)` says what went wrong in one line. The subclasses say
which step failed:

- `BrowserLaunchError`: Chromium did not start. It is not installed, or on Linux it is missing system
  libraries; the message says which command fixes it.
- `NavigationError`: the page did not load. The URL is wrong or unreachable, or `navigation_timeout` ran
  out.
- `SnapshotTimeoutError`: the whole snapshot took longer than `snapshot_timeout`.

The full Playwright error is chained as `error.__cause__`. Invalid options are a `ValueError`, not a
`SnapshotError`, because they are a bug in the calling code rather than a page that failed.
