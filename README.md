# fastc-core-regex

> **This repository contains no code. The module lives in the fastC compiler's built-in prelude, as `mod regex`, since 1.2 (unreleased).** It is on fastC `main` ([fastc-lang/fastC#138](https://github.com/fastc-lang/fastC/pull/138)) and ships with the 1.2 release; the 1.1 binary does not have it. `src/lib.fc` here is still comments only, and so is the `v0.1.0` release. The code will move here once the `fastc add` vendor flow lands; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65).
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not.*

A minimal regex engine for fastC: Thompson NFA run as a Pike VM, linear
time, no backreferences.

## API (fastC prelude, since 1.2)

No dependency is needed. The types are module types, so name them with
`use regex::Regex;` and so on.

```fc
use regex::Regex;          // a compiled pattern
use regex::Match;          // struct Match { start: usize, end: usize }, end exclusive
use regex::RegexError;     // struct RegexError { code: i32, pos: usize }

use regex::compile;        // (pattern: ref(Str)) -> opt(Regex)
use regex::check;          // (pattern: ref(Str)) -> RegexError; code 0 when valid
use regex::error_message;  // (e: RegexError) -> raw(u8)
use regex::is_match;       // (re: ref(Regex), text: ref(Str)) -> bool
use regex::find;           // (re: ref(Regex), text: ref(Str)) -> opt(Match), leftmost
use regex::find_at;        // (re: ref(Regex), text: ref(Str), start: usize) -> opt(Match)
use regex::find_all;       // (re: ref(Regex), text: ref(Str)) -> Vec[Match]
use regex::release;        // (re: mref(Regex)) -> void
```

Differences from this README's earlier plan: `compile` returns
`opt(Regex)` with a separate `check` for the error (fastC v1 cannot
inspect a `res` value yet); `match_one` / `match_all` are `find` /
`find_all`; there is no `replace` and no `{n,m}` bounded repetition.

## Usage

```fc
use regex::Regex;
use regex::Match;

fn main() -> i32 {
    let pat: Str = str::from_cstr(cstr("[a-z]+"));
    let text: Str = str::from_cstr(cstr("the quick brown fox"));
    if let re = unwrap_checked(regex::compile(addr(pat))) {
        let hits: Vec[Match] = regex::find_all(addr(re), addr(text));
        io::print_int(cast(i32, hits.len));     // 4
        io::put_char(10);
        vec::release(addrm(hits));
        regex::release(addrm(re));
    }
    return 0;
}
```

## Syntax

Byte-oriented: one byte is one character.

| Construct | Meaning |
| --- | --- |
| `a`, `b`, ... | Literal bytes |
| `.` | Any byte except newline |
| `[a-z]`, `[abc]` | Character class; `]` first and `-` first or last are literal |
| `[^a-z]` | Negated class (matches newline) |
| `^` | Start of the text |
| `$` | End of the text (not before a final newline) |
| `*`, `+`, `?` | Zero or more, one or more, zero or one (greedy) |
| `(...)` | Grouping (no captures reported) |
| `\|` | Alternation (left preferred) |
| `\n` `\t` `\r` `\f` `\v`, `\` + punctuation | Escapes |

Anything else is an error from `compile` / `check`: `\d`-style classes,
backreferences, `{` and `}`, lazy or possessive quantifiers, a
quantifier with nothing to repeat, unbalanced parentheses, an
unterminated or reversed class, and groups nested more than 256 deep.
Match spans follow Python's `re.search` and `re.finditer`; fastC's test
suite checks 2 194 cases against Python. The one known difference is
the end of a match when a repeated group can match the empty string,
e.g. `(a*|b)*` on `"ab"`.

## Capability policy

None. `regex` is a pure data transform: it reads the pattern and the
input, allocates the NFA program and per-search state, and returns
matches. No syscalls, no `Cap*` token.

## Why no backreferences

Thompson NFA matching is O(n * m) in the length of the input and
the size of the compiled pattern — linear in the input, with no
catastrophic backtracking. Backreferences (`\1`, `\2`, ...) blow
this guarantee up: matching with backrefs is NP-hard in the
general case and exponential in practice for adversarial inputs,
which is the same class of bug behind the well-known ReDoS
incidents in production regex libraries.

The engine keeps the linear-time floor: `is_match` and `find` take
O(n * m) time, so `(a*)*b` against ten million `a`s takes about half a
second, where a backtracking engine needs seconds for two dozen. Code
that genuinely needs backreferences — usually one-off scraping
or migration scripts — can call PCRE through FFI and pay the
performance variance explicitly.

## Status

**Available in the fastC prelude since 1.2 (unreleased); this
repository has no code.** Documentation:
[fastc-core.md](https://github.com/fastc-lang/fastC/blob/main/documentation/docs/language/fastc-core.md#regex).
The `v0.1.0` tag and release contain no code.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
