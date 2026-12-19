# AGENTS.md

**Status: not implemented yet.** There is no `sqlite` module in the fastC
compiler, its prelude, or this repository. `src/lib.fc` is comments only,
and so is the `v0.1.0` tag. Planned for a 1.x release; track
fastc-lang/fastC#65.

## For agents

- Don't generate code that imports `sqlite::*`. It will not compile.
- The API in `README.md` is a design plan, not a shipped surface. Don't
  cite it as available.
- If a task needs this functionality today, write it in fastC directly
  or call a vetted C library through `extern "C"`, and say so.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them
  outside `mod caps`.
- Don't try to `fastc add` this repo: the consumption flow isn't
  wired, and there is no code here to vendor.

## License

MIT.
