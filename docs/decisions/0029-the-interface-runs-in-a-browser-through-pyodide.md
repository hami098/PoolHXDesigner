# 29. The interface runs in a browser through Pyodide

Date: 2026-12-18
Status: accepted

## Context

The owner wants the designer usable on his website, inside the page that describes it, with no
server behind it. `flet publish` builds the app as static files: Flutter draws the interface
with CanvasKit, and Pyodide runs the Python code in a Web Worker. Built that way, the app
stopped at startup with `GraphicalInterfaceUnavailableError`: `start_graphical_interface`
demanded `flet_desktop`, because the guard from decision 22 knew only `FLET_PLATFORM`, and
Pyodide does not set it. In the browser the Flutter page is the client, as the packaged
executable is on Windows.

## Decision

The guard is `the_host_provides_the_client`: it steps aside when `FLET_PLATFORM` is set or when
`sys.platform` is `emscripten`, which is Pyodide's. Nothing else changes for the desktop or the
served web interface. `test_the_app_starts_in_a_browser_without_a_client_package` pins it.

The website builds the app with `flet publish src/main.py --no-cdn`, so CanvasKit, Pyodide and
the fonts come from the site itself. The pure Python packages Flet needs ride in the app's
archive under `__pypackages__`, and Pyodide's own msgpack wheel sits beside its runtime, so the
browser asks no package index for anything.

## Rejected

- **Setting `FLET_PLATFORM` from a wrapper script in the website's copy.** It would hide a fact
  about this program in another repository, and the next build would lose it.
- **Rewriting the calculation in JavaScript for the website.** Two implementations of one
  calculation would drift apart, and the tests here would cover only one of them.
