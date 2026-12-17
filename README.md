# zexek

Use zexek when you want recurrence trace on calendar files to fail loudly in CI instead of quietly in production.

Recurrence trace checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/zexek/releases) and [wiki](https://github.com/tahuq/zexek/wiki)

## The problem

What goes wrong in practice: all-day events use DATE values, not midnight date-times; and separately, exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Quick start

```sh
npx zexek sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UID collisions make clients merge unrelated events.
- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/zexek
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[WARN] zexek event=1 all-day events use DATE values, not midnight date-times
[WARN] zexek event=2 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] zexek event=3 UID collisions make clients merge unrelated events
[WARN] zexek event=4 lines longer than 75 octets must be folded
[FIXABLE] zexek event=5 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zexek only handles recurrence trace for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
