[Back to the README](../README.md)

# Development

```bash
pip install -e ".[test]"
python -m playwright install chromium
pytest                    # unit tests, plus real snapshots of local test pages on port 18030
pytest -m "not browser"   # only the tests that do not start Chromium
```

CI runs the tests on Linux with Python 3.10–3.14, on Windows and macOS, and with the oldest Playwright
that `pyproject.toml` allows. It also checks the type hints (`mypy`) and builds the package.

The README images come from the HTML files in
[`docs/images/src/`](https://github.com/NatLee/playwright-snap/tree/main/docs/images/src):
`take_demo_snapshots.py` takes the real snapshots with playwright-snap, and each HTML file says how to
render it.

Releases go to PyPI through [`.github/workflows/release.yml`](https://github.com/NatLee/playwright-snap/blob/main/.github/workflows/release.yml)
when a GitHub Release is published, using the repository secret `PYPI_API_TOKEN`; the steps are at the
top of that file.
