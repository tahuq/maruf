# maruf

maruf is a TypeScript tool that checks tsconfig.json files for strict checks that are turned off and prints a short report you can diff in CI.

Scans tsconfig.json for strict mode left off and for strict-family options set to false.

## Install

```sh
git clone https://github.com/tahuq/maruf
cd maruf
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.json
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.json", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- `"strict": false`, or no `strict` option at all.
- A strict-family option such as `strictNullChecks` or `noImplicitAny` set to `false`.
- Lines starting with `//` are skipped, since tsconfig files allow comments.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.json` file in this repository prints:

```text
sample.json:6: strictNullChecks is false, which turns off a check that strict enables
sample.json:7: noImplicitAny is false, which turns off a check that strict enables
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when maruf finds strict checks that are turned off in your tsconfig.json files, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. maruf only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

The strict flag turns on a whole family of checks, and new ones are added to it over time. Setting one strict-family option to false overrides strict for that check only. tsconfig.json allows comments and trailing commas, so it is not plain JSON. strictNullChecks catches more real bugs than any other single option in most codebases.

## Limitations

It does not follow `extends` into a base config.

## License

MIT. See [LICENSE](LICENSE).
