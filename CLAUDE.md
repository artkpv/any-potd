# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A CLI that downloads a "photo of the day" from one of several sources (Bing, NASA APOD/EPIC/Earth Observatory, Wikipedia, Met Museum, Unsplash, Flickr, Pexels). A Bash wrapper then sets the image as the desktop wallpaper. The only runtime dependency is `requests`.

## Commands

```bash
uv venv && uv pip install -e .          # installs the `any_potd` entry point (any_potd:main)
python any_potd.py <source> <target> -v # run straight from source; -v logs each step
./set_potd.sh [source] [query]          # download, resize to 1920x1080, set wallpaper (default source: bing)
```

There are no tests, linter or CI. To check a change, run the affected source against the live API with `-v` and save to a scratch path. Sources that need no key: `bing`, `nasa` (uses `DEMO_KEY`), `earthobs`, `epic`, `wikipedia`, `met`, `iotd`, `spotlight`, `natgeo`, `wallhaven`, `eso`, `webb`, `goes`, `cleveland`.

## Architecture

All the logic lives in one module, `any_potd.py`:

- **Shared helpers.** `retry_request` makes a GET with 3 retries and exponential backoff. `download_and_save` fetches the image, replaces a missing or unknown target suffix with one guessed by `detect_extension` from the Content-Type or URL, creates parent directories and prints the final path. Each source calls `download_and_save` at the end.
- **One `download_<source>(target, ...)` function per source.** Each one resolves an image URL from that service's API, RSS feed or page, then hands it to `download_and_save`. Sources that pick at random (Met, Pexels) choose from a fetched batch to give more variety.
- **Feed helpers.** `fetch_rss_items` and `download_first_available` back the RSS-based sources. `download_nasa` tries api.nasa.gov once, then falls back to the `science.nasa.gov/feed/apod-basic/` feed (what the APOD page links to).
- **`main()`** handles argparse. API keys default to the `NASA_API_KEY`, `UNSPLASH_API_KEY`, `FLICKR_API_KEY` and `PEXELS_API_KEY` env vars. Older sources are dispatched through an `if/elif` chain, which also checks for required keys. No-key sources that take only `target` are dispatched through the `NO_KEY_SOURCES` dict. Any exception becomes `Error: ...` on stderr and exit code 1. A global `VERBOSE` flag controls `log_verbose`.

**Adding a source touches several places:** the `download_*` function, the argparse `choices` list, the epilog help text, the `main()` dispatch (or `NO_KEY_SOURCES`), the README tables, the source list in `~/bin/fzf-launcher.d/wallpaper`, and the key handling in `set_potd.sh` if the source needs a key.

## Desktop integration (`set_potd.sh`)

- It calls `/usr/bin/python3` on `any_potd.py` directly, not the installed entry point. It resolves its own directory through symlinks, because it is invoked from elsewhere.
- It writes `~/Downloads/pictures/<source>-potd.jpg`, crops that file in place with ImageMagick (`magick`), and repoints the symlink `~/Downloads/pictures/last-potd.jpg` to it.
- **Wallpaper backend:** on Wayland/Sway it runs `swaymsg output '*' bg … fill`; otherwise it uses `feh`. Failures are reported through `notify-send`.
- **External consumers depend on the `last-potd.jpg` path:** `~/.config/sway/config` (the `output * bg` line), `~/bin/lock.sh`, `~/bin/fehbg`, and the launcher `~/bin/fzf-launcher.d/wallpaper`, which runs this script by its absolute path in this directory. Don't rename that path or move the script without updating those files.

## Known inconsistencies

- `pyproject.toml` says version `1.0.0` and its description mentions National Geographic, which is not a source. The README changelog is at v1.1.0.
