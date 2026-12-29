# blood-demo

`bloodnotes`: a tiny todo/notes CLI written in [Blood](https://github.com/anomalyco/blood)
(pre-alpha). Builds happen only in GitHub Actions.

```
bloodnotes add <text...>   Add a note
bloodnotes list            List all notes
bloodnotes done <id>       Mark a note as done
bloodnotes remove <id>     Remove a note
bloodnotes stats           Show how many notes are open and done
bloodnotes help            Show this help
```

Notes are stored as JSON in `./bloodnotes.json` (set `BLOODNOTES_FILE` to use another file).

## What it shows

- `@derive(std.Json)` for the on-disk format
- the `std.sys.Fs` service for file access
- tests that swap in `provide { std.sys.MemFs }` (no real disk), plus a property test
  driven by `std.Tape`

## Build

CI (`.github/workflows/build.yml`) installs Blood 0.0.26, runs `blood test` and
`blood build` on Linux x64 and (experimental) Windows x64, and uploads the binaries as artifacts.
