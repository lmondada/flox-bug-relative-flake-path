# Flox Bug: `path:` flake not resolved relative to environment directory

## Summary

When running `flox edit` from a **subdirectory** of the environment root, Flox
fails to resolve `path:` flake references. The path is resolved relative to the
current working directory instead of relative to the environment directory.

## Steps to Reproduce

1. Clone this repo:
   ```
   git clone https://github.com/lmondada/flox-bug-relative-flake-path
   cd flox-bug-relative-flake-path
   ```

2. The manifest (`.flox/env/manifest.toml`) starts with the flake **commented out**:
   ```toml
   [install]
   # dummy.flake = "path:.flox/flakes/dummy"
   ```

3. Enter a subdirectory:
   ```
   cd subdir
   ```

4. Run `flox edit` (pointing to the parent environment) and **uncomment** the
   `dummy.flake` line, then save:
   ```
   flox edit -d ..
   ```
   Uncomment the line so it reads:
   ```toml
   dummy.flake = "path:.flox/flakes/dummy"
   ```

5. Observe the error — Flox cannot find `.flox/flakes/dummy` because it
   resolves the path relative to `subdir/` (the CWD) instead of `../`
   (the environment directory).

## Expected Behavior

`path:` references in the manifest should be resolved relative to the
**environment directory** (where `.flox/` lives), regardless of the current
working directory when `flox edit` / `flox activate` is invoked.

## Actual Behavior

Flox resolves `path:.flox/flakes/dummy` relative to the shell's CWD, so it
looks for `subdir/.flox/flakes/dummy`, which does not exist, and reports a
file-not-found error.

## Environment

- Flox version: `flox --version`
- OS: Linux (x86_64)

## Directory Structure

```
.
├── .flox/
│   ├── env/
│   │   └── manifest.toml   ← references path:.flox/flakes/dummy
│   └── flakes/
│       └── dummy/
│           └── flake.nix   ← the dummy flake
├── subdir/                 ← running flox edit from here triggers the bug
└── README.md
```
