# zexek

Regular expression safety checker: zexek reads the patterns in your code and warns about those that can take exponential time on hostile input.

## The failure it prevents

A pattern such as `^(a+)+$` answers instantly for `aaaa`. Give it forty letters followed by `!` and a backtracking engine tries every way of splitting those letters between the two loops before giving up. One request like that pins a CPU core for hours, and the request can be sent by anyone who can fill in a form.

## Using it

```sh
zexek src/**/*.js
```

```
src/validate.js:18  EXPONENTIAL  ^(\w+\s?)*$
    attack string: "a" * 30 + "!"
src/routes.js:44    POLYNOMIAL   \s*,\s*$
    attack string: " " * 20000 + "x"
```

Every report comes with an input that triggers the slowdown, so you can confirm it in a console before changing anything.

## How it decides

The pattern is turned into an automaton. zexek looks for two different paths that consume the same text and return to the same state, which is the structural cause of runaway backtracking. Nested quantifiers are the familiar example, but overlapping alternatives such as `(\d|\d\d)+` cause it too. Because the analysis is structural, a clever anchor can occasionally make a flagged pattern harmless; the attack string lets you check.

## Install

`cabal install` from the source tree with GHC 9.4. Sources in JavaScript, Python, Java and Ruby are recognised by their extension, and patterns built at run time by joining strings are skipped with a note.

## Flags

- `--engine pcre` or `re2` selects the semantics to assume. Under `re2` nothing is exponential, so only memory heavy constructions are listed.
- `--max-length 200` treats inputs as capped at that size and hides findings that stay under a millisecond.
- `--pattern '...'` checks one expression from the command line.
- `--allow zexek.allow` accepts reviewed findings, one hash per line.

## Rewriting a bad pattern

Make each character belong to exactly one part of the expression. `^(\w+\s?)*$` becomes `^\w+(\s\w+)*\s?$`, where a space is now required between words and no split is ambiguous. Atomic groups and possessive quantifiers also help where the engine has them. Capping input length before matching is a sound second defence and takes one line.

## Return codes

0 if nothing is found, 1 for polynomial findings, 2 for exponential ones. Pipelines normally fail on 2 and print 1 as a warning.

## Blind spots

Backreferences and lookarounds take a pattern beyond what the automaton can model. Those are reported as `UNKNOWN` instead of safe. The tool also judges each expression alone, so a modest pattern applied in a loop over a large document can still be slow for reasons it will never see.

## Where hostile input arrives

Start with patterns that touch request headers, query strings, file names and message bodies. A slow expression applied to your own configuration file is a curiosity; the same one applied to a `User-Agent` header is an outage waiting for a volunteer. `--sources web.zexek` lets you name the variables that carry outside data, and findings on those are moved to the top of the report.
