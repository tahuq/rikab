# rikab

rikab exists because form audit on HTML pages kept going wrong in our scripts.

Form audit checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/rikab/releases) and [wiki](https://github.com/tahuq/rikab/wiki)

## Quick start

```sh
npx rikab sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Inline event handlers block a strict content security policy. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Setup

```sh
npm install github:tahuq/rikab
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present.

## Example run

```
[OK] rikab page=1 inline event handlers block a strict content security policy
[WARN] rikab page=2 heading levels are often skipped, which hurts navigation for
[WARN] rikab page=3 the lang attribute affects hyphenation and screen reader voi
[OK] rikab page=4 a canonical link only helps when it points to a reachable pa
[OK] rikab page=5 browsers repair broken markup differently than strict parser
[WARN] rikab page=6 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rikab only handles form audit for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
