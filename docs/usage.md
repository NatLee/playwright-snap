[Back to the README](../README.md)

# Usage

## Installation

```bash
pip install playwright-snap
python -m playwright install chromium
```

The second line downloads the Chromium build that your Playwright version drives, into your user
cache folder. Do it once, and again after upgrading Playwright. Only taking snapshots? Add
`--only-shell` to download just the headless part, which saves about 400 MB of disk space.

On Linux, Chromium also needs some system libraries. Playwright installs them for you on Debian and
Ubuntu (for example in a `python:3.12-slim` Docker image); it needs root:

```bash
python -m playwright install --with-deps chromium
```

The package is called playwright-snap on PyPI and is imported as `playsnap`: a name that starts with
`playwright` would make Playwright mistake this package's code for its own. It works on Python
3.10–3.14, on Linux, macOS and Windows. The latest code is a
`pip install git+https://github.com/NatLee/playwright-snap` away.

## Command line

```console
$ playwright-snap --url https://example.com
------------- Parameters ---------------
URL: https://example.com
Type: img
--------------- Base64 ------------------
iVBORw0KGgoAAAANSUhEUgAABkAAAAOECAIAAAB2L2r1AAAQAElEQVR4nOz9…
-------------------------------------
```

`--type img` (the default) prints the PNG, `--type pdf` the PDF. The base64 text is always on line 5,
so you can save the file from the shell:

```bash
playwright-snap --url https://example.com --type pdf | sed -n 5p | base64 -d > example.pdf
```

`python -m playsnap` does the same. The exit status is 0 when it worked, 1 when the snapshot
failed (the reason goes to stderr), and 2 when `--url` is missing or `--type` is not `img` or `pdf`.

## Use it in a web app

[`example/`](https://github.com/NatLee/playwright-snap/tree/main/example) is a small Flask app: type a URL,
press a button, and the server returns the snapshot, which the page shows as an image or an inline PDF.
It is pyppeteer-snap's example with the import changed.

```bash
pip install playwright-snap flask
python -m playwright install chromium
cd example
python main.py   # then open http://127.0.0.1:9898
```

Don't put it on the internet as it is: it opens any URL a visitor types, including addresses inside your
own network.
