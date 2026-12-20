# AGENTS.md

**Status: this repository contains no code.** The module lives in the
fastC compiler's built-in prelude as `mod regex` since 1.2 (unreleased;
on fastC `main`, fastc-lang/fastC#138). `src/lib.fc` is comments only,
and so is the `v0.1.0` tag. Track fastc-lang/fastC#65.

## For agents

- Call `regex::compile`, `regex::is_match`, `regex::find` and
  `regex::find_all` directly (see `README.md`); they need a fastC 1.2
  compiler or one built from `main`.
- Only the syntax in `README.md` is supported: no `\d`, `\w`, `{n,m}`,
  backreferences or lazy quantifiers. Write `[0-9]` for `\d`.
- `compile` returns `opt(Regex)`; call `regex::check` for the error.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them
  outside `mod caps`.
- Don't try to `fastc add` this repo: the consumption flow isn't
  wired, and there is no code here to vendor. The prelude has it.

## License

MIT.
