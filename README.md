# fastc-core-regex

> **Not implemented yet.** Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). There is no `regex` module in the fastC compiler or its prelude, and this repository contains no code (`src/lib.fc` is comments only, and so is the `v0.1.0` release). The API below is a design plan, not a shipped surface.
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not.*

Minimal regex engine for fastC — Thompson NFA, no backreferences.

## Planned API

Design intent only. None of these functions exist yet, and the signatures may change before they ship.

```fc
use regex::Regex;          // opaque compiled pattern
use regex::Match;          // struct Match { start: usize, end: usize }
use regex::RegexError;     // compile-time syntax error

use regex::compile;        // (pattern: Str) -> res(Regex, RegexError)
use regex::match_one;      // (re: ref(Regex), text: Str) -> opt(Match)
use regex::match_all;      // (re: ref(Regex), text: Str) -> Vec[Match]
use regex::replace;        // (re: ref(Regex), text: Str, replacement: Str) -> Str
use regex::release;        // (re: Regex) -> void
```

`match_one` returns the leftmost match or `None`. `match_all`
returns every non-overlapping match left-to-right. `replace`
substitutes every match with the replacement string.

`release` is explicit cleanup. A `Drop` impl lands in a later
v1.x slice once the language-level destructor story settles —
the surface above is the planned floor.

## Planned syntax

| Construct | Meaning |
| --- | --- |
| `a`, `b`, ... | Literal characters |
| `.` | Any character except newline |
| `[a-z]` | Character class |
| `[^a-z]` | Negated character class |
| `^` | Start anchor |
| `$` | End anchor |
| `*` | Zero or more (greedy) |
| `+` | One or more (greedy) |
| `?` | Zero or one (greedy) |
| `{n,m}` | Bounded repetition |
| `(...)` | Grouping |
| `\|` | Alternation |

Anything outside this table will be a syntax error from `compile`.

## Planned usage

Illustrative only: this does not compile today.

```fc
use regex::compile;
use regex::match_one;
use regex::match_all;
use regex::release;
use io::println;
use io::print_int;
use io::put_char;

fn main() -> i32 {
    let re: Regex = compile(cstr("[a-z]+"))?;
    let text: Str = cstr("the quick brown fox");

    // Leftmost match.
    let first: opt(Match) = match_one(ref(re), text);
    if (is_some(first)) {
        println(cstr("found a word"));
    }

    // Count every non-overlapping match.
    let hits: Vec[Match] = match_all(ref(re), text);
    print_int(len(hits));
    put_char(10);

    release(re);
    return 0;
}
```

## Capability policy (planned)

None planned. `regex` will be a pure data transform — it reads the
pattern and the input, allocates internal state for the NFA, and
returns matches. No syscalls, no ambient I/O, no `Cap*` token.

## Why no backreferences

Thompson NFA matching is O(n * m) in the length of the input and
the size of the compiled pattern — linear in the input, with no
catastrophic backtracking. Backreferences (`\1`, `\2`, ...) blow
this guarantee up: matching with backrefs is NP-hard in the
general case and exponential in practice for adversarial inputs,
which is the same class of bug behind the well-known ReDoS
incidents in production regex libraries.

fastc-core-regex is designed around the linear-time floor. Code
that genuinely needs backreferences — usually one-off scraping
or migration scripts — can call PCRE through FFI and pay the
performance variance explicitly.

## Status

**Not implemented.** The `v0.1.0` tag and release contain no code. Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65).

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
