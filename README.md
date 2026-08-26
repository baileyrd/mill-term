# mill-term — archived, moved to Rusty Mill

**This repository is archived.** `mill-term` now lives in the
[Rusty Mill monorepo](https://github.com/Rusty-Mill/rusty_mill) as
[`crates/mill-term`](https://github.com/Rusty-Mill/rusty_mill/tree/main/crates/mill-term),
with full commit history preserved via `git subtree`. Please file issues
and pull requests against the new location — this repo is read-only.

If you depend on this crate via a `git` dependency, repoint it at
`https://github.com/Rusty-Mill/rusty_mill.git` (the crate name is
unchanged, so Cargo's git dependency resolution still finds it).

---

*The README below is preserved as it was at the time of the merge, for
historical reference.*

# mill-term

MSYS2 & Git Bash replacement environment launcher for Rusty Mill: hosts a
real [`rusty_term`](../rusty_term)-rendered terminal session running
[`rush`](../rush), with a real [`rusty_git`](../rusty_git)-powered
repo-status banner, and the sibling `rgit`/`rsed`/`rawk` tool binaries put
on the child's `PATH`.

## What's real

- **Terminal hosting**: calls `rusty_term::runtime::run` directly (the same
  function `rusty_term`'s own binary uses), constructing a real `Backend`,
  `Grid`, and `Config` with `shell` set to a resolved `rush` binary — a real
  PTY-backed terminal session, not a bare subprocess status wait.
- **Git status banner**: `rusty_git::Repository::open`/`current_branch`/
  `status` power a real "current branch + pending change count" line at
  startup.
- **Tool discovery**: `resolve_tool`/`find_sibling_binary` locate `rush`,
  `rgit`, `rsed`, `rawk` — first via `PATH` (the "properly installed" case),
  falling back to a sibling dev-workspace build. The found tools'
  directories are prepended to the hosted session's `PATH`.

`rusty_text` is intentionally **not** a Cargo dependency: there's no
non-contrived use for a sed/awk engine in a terminal launcher's own startup
logic. Its `rsed`/`rawk` binaries are still made reachable via the same
sibling-binary lookup as `rgit`, without a Rust-level dependency on the
crate that builds them.

## Testing note

`cargo test` covers the pure logic (`find_sibling_binary`/`resolve_tool`/
`augmented_path`). The actual interactive terminal session **cannot be
end-to-end tested from a non-interactive/piped shell** — a real terminal
emulator needs a real console; verify interactively.
