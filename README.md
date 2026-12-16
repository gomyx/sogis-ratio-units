# sogis-ratio-units

I wrote sogis-ratio-units after the third time ratio units in measured quantities broke a release; it is one TypeScript file.

sogis-ratio-units - ratio units for measured quantities, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ratio units
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/sogis-ratio-units/releases) and [wiki](https://github.com/gomyx/sogis-ratio-units/wiki)

## Getting it

```sh
npm install github:gomyx/sogis-ratio-units
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sogis-ratio-units sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, the abbreviation m can mean metre or minute depending on context.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
sogis-ratio-units [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
sogis-ratio-units [note] quantity #2: the abbreviation m can mean metre or minute depending on con
sogis-ratio-units [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
sogis-ratio-units [repair] quantity #4: dimensionless ratios still need a stated base to compare
sogis-ratio-units [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
