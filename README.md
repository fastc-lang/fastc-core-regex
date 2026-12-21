# fastc-core-regex

[![CI](https://github.com/fastc-lang/fastc-core-regex/actions/workflows/ci.yml/badge.svg)](https://github.com/fastc-lang/fastc-core-regex/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/fastc-lang/fastc-core-regex?sort=semver)](https://github.com/fastc-lang/fastc-core-regex/releases) [![License](https://img.shields.io/github/license/fastc-lang/fastc-core-regex)](LICENSE)

> **Status: shipped in the fastC prelude; this package is a facade over it.** The implementation is `mod regex` in the fastC compiler's built-in prelude (since fastC 1.2), so every fastC program can already `use regex::...;` with no dependency. `src/lib.fc` re-exports that surface so the package can be added with `fastc add`, pinned by commit and sha256, and imported under its own name. It has no implementation of its own; moving the code into this repository is tracked in [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). CI builds and runs the example against the latest fastC release and against fastC main (built from source) on every push and weekly.
>
> *Correction (2026-12-20): up to and including the `v0.1.0` tag, `src/lib.fc` in this repository was comments only, and an earlier README described the package as not implemented or as shipping from this repository. 0.2.0 is the first version with code.*

Linear-time regular expressions (Thompson NFA / Pike VM) for [fastC](https://github.com/fastc-lang/fastC).

## Two ways to use it

**From the prelude (no dependency).** Works in any fastC program:

```c
use regex::<name>;
```

**As a package.** Pins the code you depend on and shows its capabilities at `fastc add` time:

```bash
fastc add https://github.com/fastc-lang/fastc-core-regex --name fastc_core_regex
```

```c
mod fastc_core_regex;
use fastc_core_regex::<name>;
```

Both run the same code: the package calls into the prelude module. `--name fastc_core_regex` is needed on fastC 1.3, where the default dependency name `fastc-core-regex` cannot appear in a `mod` line; from fastC 1.4 the default works and is imported as `mod fastc_core_regex;`. Do not name the dependency `regex`: that collides with the prelude module (`redefinition of 'regex'`).

## API

```c
// Types, re-exported: Regex, Match { start: usize, end: usize }, RegexError { code: i32, pos: usize }
pub fn compile(pattern: ref(Str)) -> opt(Regex)
pub fn check(pattern: ref(Str)) -> RegexError             // code 0 when valid
pub fn error_message(e: RegexError) -> raw(u8)
pub fn is_match(re: ref(Regex), text: ref(Str)) -> bool
pub fn find(re: ref(Regex), text: ref(Str)) -> opt(Match)
pub fn find_at(re: ref(Regex), text: ref(Str), start: usize) -> opt(Match)
pub fn find_all(re: ref(Regex), text: ref(Str)) -> Vec[Match]
pub fn release(re: mref(Regex)) -> void
```

## Notes

Matching runs in time linear in the text (no backtracking), so there are
no backreferences or lookaround. Patterns and text are bytes, not Unicode
code points. No capability is needed. See the fastC docs
(`fastc-core` page, regex section) for the supported syntax.

## Capabilities

None. Every function here is a pure computation or a read of process state.

## Example

[`examples/smoke.fc`](examples/smoke.fc), run in a project that added this package (`fastc run`):

```c
// fastc-core-regex smoke test. Finds the first number in a line and exits 0.

mod fastc_core_regex;

use fastc_core_regex::Regex;
use fastc_core_regex::Match;
use fastc_core_regex::RegexError;
use fastc_core_regex::compile;
use fastc_core_regex::find;
use fastc_core_regex::find_all;
use fastc_core_regex::is_match;
use fastc_core_regex::check;
use fastc_core_regex::release;

fn main() -> i32 {
    let p: Str = str::from_cstr(cstr("[0-9]+"));
    let text: Str = str::from_cstr(cstr("order 66, aisle 7"));
    let bad: Str = str::from_cstr(cstr("a(b"));
    if let re = unwrap_checked(compile(addr(p))) {
        let r: Regex = re;
        let all: Vec[Match] = find_all(addr(r), addr(text));
        let first: Match = unwrap_or(find(addr(r), addr(text)), Match { start: cast(usize, 0), end: cast(usize, 0) });
        let good: bool = (is_match(addr(r), addr(text)) && ((vec::len(addr(all)) == cast(usize, 2)) && ((first.start == cast(usize, 6)) && (first.end == cast(usize, 8)))));
        release(addrm(r));
        let bad_err: RegexError = check(addr(bad));
        if (good && (bad_err.code != 0)) {
            return 0;
        }
    }
    return 1;
}
```

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) fails if `src/lib.fc` has no code or no public items, installs fastC (the latest release, cosign-verified as in the fastC install docs, and in a second job fastC main built from source), type-checks and format-checks `src/lib.fc`, then creates a project with `fastc new`, adds this repository with `fastc add` at the commit under test, and runs `examples/smoke.fc`. It runs on Linux and macOS, on every push and pull request and weekly, so a change to the prelude surface breaks this build on fastC main before it ships in a release.

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading, and bump `version` in `fastc.toml`.
2. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. [`.github/workflows/release.yml`](.github/workflows/release.yml) creates the GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
