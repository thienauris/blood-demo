# blood-demo

`bloodnotes`: a tiny todo/notes app written in [Blood](https://github.com/anomalyco/blood)
(pre-alpha), as a CLI and as a small dark desktop window (`bloodnotes-ui`). Builds happen only in
GitHub Actions.

```
bloodnotes add <text...>   Add a note
bloodnotes list            List all notes
bloodnotes done <id>       Mark a note as done
bloodnotes remove <id>     Remove a note
bloodnotes stats           Show how many notes are open and done
bloodnotes help            Show this help
```

`bloodnotes-ui` shows the same notes in a window: type a note and press Add (or Enter), flip a
note's switch to mark it done, press Remove to delete it. The footer shows `N open, M done`.

Both programs keep their notes as JSON in `bloodnotes.json` next to the executable (set
`BLOODNOTES_FILE` to use another file), so the CLI and the window share one list. If the window
cannot read the file, it shows an error and never overwrites it.

## Layout

| Path | What |
|---|---|
| `src/bloodnotes.blood` | the store, JSON load/save, notes path, and the CLI (`bloodnotes.main`) |
| `gui/src/bloodnotes_ui.blood` | the window (`bloodnotes_ui.main`): `draw`, `on`, `persist` |
| `*_tests.blood` | tests; the GUI tests drive `on` directly and through a headless `ui.Scene` |
| `workspace.blood` | the root package and `gui/` as one workspace, so the GUI reuses the store |
| `package.lock` | pins Blood's `ui` and `ui.app` packages at v0.0.26 |

## What it shows

- `@derive(std.Json)` for the on-disk format
- the `std.sys.Fs` service for file access
- tests that swap in `provide { std.sys.MemFs }` (no real disk), plus a property test
  driven by `std.Tape`
- Blood's `ui` package: `ui.kit` controls (field, button, switch, divider) on Direct3D 12 on
  Windows, with no extra DLLs to ship

## Build

CI (`.github/workflows/build.yml`) installs Blood 0.0.26 and runs:

- Linux x64: tests, the CLI build and a smoke test, plus the GUI tests (headless)
- Windows x64: tests, the CLI build and a smoke test
- Windows x64 GUI: the GUI tests, `bloodnotes-ui.exe`, its DLL imports, and a launch check that a
  window opens

Each job uploads its binary as an artifact.
