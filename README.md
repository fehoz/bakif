# bakif

Need secret trace for environment files without pulling in a framework? bakif does that one job in plain TypeScript.

bakif: compact env utility for secret trace (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about secret trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bakif/releases) and [wiki](https://github.com/fehoz/bakif/wiki)

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/bakif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx bakif input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones.

## Example report

```
bakif: variable 1: ok - export prefixes are accepted by some loaders and not others
bakif: variable 2: warn - .env files have no single standard for quoting or escaping
bakif: variable 3: fix - secrets end up in .env files that get committed
bakif: variable 4: ok - variable expansion like ${VAR} is loader-specific
bakif: variable 5: fix - multi-line values need quotes and are often mishandled
bakif: variable 6: fix - duplicate keys silently override earlier ones
bakif: variable 7: warn - export prefixes are accepted by some loaders and not others
bakif: variable 8: fix - .env files have no single standard for quoting or escaping
bakif: variable 9: ok - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
