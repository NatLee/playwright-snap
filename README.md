<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/playwright-snap/main/docs/images/hero-dark.webp">
    <img src="https://raw.githubusercontent.com/NatLee/playwright-snap/main/docs/images/hero-light.webp" alt="playwright-snap: give it a URL, a headless Chromium driven by Playwright renders the page, and you get a PNG (str) or a PDF (bytes) back as base64. Coming from pyppeteer-snap, only the import changes.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/playwright-snap/actions/workflows/test.yml"><img src="https://github.com/NatLee/playwright-snap/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <a href="https://pypi.org/project/playwright-snap/"><img src="https://img.shields.io/pypi/v/playwright-snap" alt="PyPI version"></a>
  <a href="https://pypi.org/project/playwright-snap/"><img src="https://img.shields.io/pypi/pyversions/playwright-snap" alt="Python versions"></a>
  <a href="https://github.com/NatLee/playwright-snap/blob/main/LICENSE"><img src="https://img.shields.io/github/license/NatLee/playwright-snap" alt="License: MIT"></a>
</p>

playwright-snap takes a snapshot of a web page and hands it to you: a PNG of what fits in the browser
window, or a PDF of the whole page on a single sheet. It opens the page in a headless Chromium (no
window) through [Playwright](https://playwright.dev/python/), so JavaScript-heavy pages render like they
do in a real browser. One function call, nothing written to disk.

It is the maintained successor of [pyppeteer-snap](https://github.com/NatLee/pyppeteer-snap), which is
built on the no longer maintained Pyppeteer and its old Chromium. The functions have the same names,
arguments and return values, so moving over is a one-line change, see
[Coming from pyppeteer-snap](https://github.com/NatLee/playwright-snap/blob/main/docs/migration.md#coming-from-pyppeteer-snap).

## Installation

```bash
pip install playwright-snap
python -m playwright install chromium
```

The second line downloads the Chromium build that Playwright drives. Do it once, and again after upgrading
Playwright. On Debian, Ubuntu or in a `python:3.12-slim` container, add the system libraries too (needs root):
`python -m playwright install --with-deps chromium`.

It works on Python 3.10–3.14, on Linux, macOS and Windows, and is imported as `playsnap`.
[More about installing](https://github.com/NatLee/playwright-snap/blob/main/docs/usage.md#installation).

## Quick start

```python
from playsnap import get_image_snapshot_by_url, get_pdf_snapshot_by_url

png = get_image_snapshot_by_url("https://example.com")  # PNG as base64 str
pdf = get_pdf_snapshot_by_url("https://example.com")    # PDF as base64 bytes

print(png[:20])  # iVBORw0KGgoAAAANSUhE
print(pdf[:20])  # b'JVBERi0xLjQKJdPr6eEK'
```

Here is what you get for the same page (real output, decoded):

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/playwright-snap/main/docs/images/demo-dark.webp">
    <img src="https://raw.githubusercontent.com/NatLee/playwright-snap/main/docs/images/demo-light.webp" alt="The same page captured three times: get_image_snapshot_by_url returns a PNG of the 1600 x 900 browser window, is_mobile=True gives the phone layout of a 390 x 844 window, and get_pdf_snapshot_by_url returns the whole page on a single PDF sheet">
  </picture>
</p>

Rather have the file itself, other window sizes, and an exception when it fails?

```python
from playsnap import SnapshotOptions, snap_pdf, snap_png

phone = SnapshotOptions(width=390, height=844, is_mobile=True, device_scale_factor=2)

with open("example.png", "wb") as f:
    f.write(snap_png("https://example.com", phone))   # a 780 x 1688 PNG
with open("example.pdf", "wb") as f:
    f.write(snap_pdf("https://example.com"))          # one sheet, 1600 px wide
```

There is also a command line: `playwright-snap --url https://example.com --type pdf`.

## Documentation

| Page | What's in it |
|---|---|
| [API reference](https://github.com/NatLee/playwright-snap/blob/main/docs/api.md) | Every function, all options, async sessions, errors |
| [Usage](https://github.com/NatLee/playwright-snap/blob/main/docs/usage.md) | Installing, the command line, using it in a web app |
| [Coming from pyppeteer-snap](https://github.com/NatLee/playwright-snap/blob/main/docs/migration.md) | What changes (one import) and what differs |
| [Development](https://github.com/NatLee/playwright-snap/blob/main/docs/development.md) | Tests, how the pictures are made, releases |

## License

[MIT](https://github.com/NatLee/playwright-snap/blob/main/LICENSE)
