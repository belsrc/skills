---
name: code-hygiene-triage
description: Find unused code, dependencies and import cycles with fallow and sem, verify each finding, report, and offer fixes. Explicit invocation only.
disable-model-invocation: true
---

# code-hygiene-triage

Run fallow, verify every finding against the real code, report true and false positives, then offer to fix or ignore each true one. Fallow is static analysis. Projects that load code through registries, plugins, dynamic imports or generated entry points produce false positives, so expect some. Never trust a finding without checking it.

## 1. Run fallow

Pick the fallow runner from the project's package manager. Check the `packageManager` field in `package.json`, then the lockfile (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lockb` or `bun.lock`). Use the matching runner, and call it `<fallow>` below:

- pnpm: `pnpm exec fallow`
- npm: `npx --no-install fallow`
- yarn: `yarn fallow`
- bun: `bunx fallow`
- No lockfile, or fallow is installed globally: `fallow`

If fallow is not installed, tell the user and stop. Do not install it without asking. If the project has no `package.json`, use the global `fallow` and treat dependency findings with extra care.

Run these from the repo root, one at a time. Add `--format json --quiet` so output is easy to parse. Run them in parallel with `codemode` or a single bash call if you like. Save each output to a temp file.

```
<fallow> dead-code --unused-deps --format json --quiet
<fallow> dead-code --unused-types --format json --quiet
<fallow> dead-code --unused-files --format json --quiet
<fallow> dead-code --unused-exports --format json --quiet
<fallow> dead-code --test-only-exports --format json --quiet
<fallow> architecture --cycles --format json --quiet
```

Fallow exits non-zero when it finds issues. That is not a failure. If a command errors (exit 2 or no output), report it and continue with the rest.

## 2. Verify each finding

Treat every finding as a claim to disprove. The steps in this section are requirements, not suggestions. Do not substitute a cheaper check (for example a single grep) for a required one, and do not decide on your own that a step is unnecessary. The tools see different things: `fallow --trace` resolves barrels, re-exports and type-only imports that grep misses, and `sem callers` separates test, same-file and cross-file callers that grep cannot. A verdict built on grep alone is a guess. If a required step cannot run (a command fails, a tool is missing), say so in the report and mark the affected findings uncertain. Do not silently skip it.

Required for every export, type and test-only-export finding, except findings covered by a shared chain (see below): run `fallow --trace`, and run `sem callers` if `sem` is installed. Use fallow's own tracing first:

- Unused file: `<fallow> dead-code --trace-file <path>`
- Unused export or type: `<fallow> dead-code --trace <file>:<export>`; for exact TypeScript consumers add `--type-aware --symbol-impact <file>:<export>`
- Unused dependency: `<fallow> dead-code --trace-dependency <name>`
- Cycle: `<fallow> trace --path <from> <to>`, then read the import lines

If the `sem` CLI is installed (`which sem`), use it for a fast first pass on exports, types and test-only exports. Otherwise skip this step.

- `sem find <name>` lists definitions, including test suites with the same name.
- `sem callers <name> [--file <path>]` lists direct callers and references. Read it in three parts: test entities, same-file callers (used only by its own file's code means internal only), and production callers in other files. `(callers: none)` plus no tests means dead; `none` with test callers only means test-only.
- `sem impact "function <name>" --file <path>` shows dependents and affected tests.

`sem` misses some references, notably cross-file array spreads like `[...fooRules]`, dynamic loads and string-built references. Treat "no callers" as a lead, never as proof. Always confirm an internal only, test-only or dead verdict with `fallow --trace` and grep. Use sem callers as positive evidence for in use.

Then check what static analysis misses, using `grep`:

- Dynamic loading: `import()`, `require`, string-built paths, registries, glob or directory scans (see `dynamicallyLoaded` and `entry` in `.fallowrc.json`)
- Public API: `package.json` `exports`, `bin`, `files`, and anything re-exported from a published entry point
- Non-TS consumers: scripts, config files, `package.json` scripts, docs, generated or bundled content directories, evals, fixtures
- Deps: used only in CLI scripts, config files, package manager scripts, or as peer or type-only packages
- Test-only exports: confirm no production caller, check whether the symbol is used in its own file, and check what the importing tests use it for
- Cycles: type-only imports are usually harmless. Say so if every edge in the cycle is `import type`.

Verification is complete before you report. Do not show the report until every finding has a verdict from the list below. Do not report "I did not trace these", "likely", or "probably", and do not offer to trace later. Large counts are not a reason to skip: delegate.

If there are more than 10 findings in total, or more than 5 in any one category, you must spawn `general-purpose` or `Explore` subagents in one parallel batch. Do not do this work inline instead. Many findings blow out your own context and lead to shortcuts. Split by category and by directory, roughly 10 to 15 findings per agent, so an 80-finding category becomes several agents. Each gets a self-contained list of findings and the checks above. They report, for every finding in their list: finding, verdict, and evidence. They must not edit files. Tell them to run `fallow dead-code --trace <file>:<export>` (and `sem callers` if available) for each finding, and to follow any aggregator array or registry up to the production `import()` or entry point rather than stopping one hop short. Wait for all of them. Check that every finding has a verdict, and re-dispatch any that are missing. Spot-check a sample of verdicts before you rely on them.

The only exception to per-finding tracing is a shared chain: findings that are listed in the same aggregator array (for example rule constants in one `*Rules` array). For each such array, run `fallow --trace` and `sem callers` on at least one member and follow the chain to the production `import()` or entry point. Every other finding needs its own trace. Each finding still gets its own verdict.

### Verdicts for exports, types and test-only exports

Sort each finding by who actually uses the symbol. These names are fixed so reports stay consistent:

- **In use**: the exported name is needed by something outside its own file in production: a non-test file imports it by name (directly or through a barrel), it is public API (`package.json` `exports` or `bin`), or it is loaded dynamically by name or path. Name the consumer file and line. Fallow's finding is a false positive. Tests may use it too. Reaching production only through a same-file array or object that contains the symbol (for example `export const fooRule = ...` listed in an exported `rules` array that a registry loads) does NOT count: the array is the consumer, and the `export` keyword on the symbol is still only used by tests. That case is internal only.
- **Internal only**: used inside its own file (by another function, or by being listed in a same-file array that production reaches), with no production file importing the symbol by name. The `export` keyword serves no production use. If tests import it, list them, and say it looks exported for testing. Do not claim intent you cannot prove.
- **Test-only**: no production use at all, and not used in its own file. Only tests use it. Production-dead code that its tests keep alive. Before choosing this bucket, check what the importing tests do with it. A shared fixture or helper that tests use to exercise other modules is test support: report it as internal only or in use, not test-only.
- **Dead**: not used anywhere. Not in its own file, not elsewhere, not in tests. A JSDoc example or comment is not a use.

Use **Uncertain** only after tracing, when a human decision is still needed. Say what you checked and what the open question is. "Not checked" is never a valid reason.

### Verdicts for dependencies, files and cycles

- **True**: confirmed unused or confirmed cycle, with evidence.
- **False positive**: a consumer exists. Name it. Note whether a `.fallowrc.json` entry or an ignore comment would silence it.
- **Uncertain**: same rule as above.

## 3. Report

Print one report. Use plain ASCII punctuation. Per category (unused deps, unused types, unused files, unused exports, test-only exports, cycles):

- A count line. For exports, types and test-only exports: `raw / in use / internal only / test-only / dead / uncertain`. For other categories: `raw / true / false positive / uncertain`. The verdict counts must add up to the raw count.
- A table with one row per finding, with columns: `#`, location, finding, verdict, evidence (one line). Rows may be collapsed only when findings share a verdict, evidence and fix (for example many constants listed in the same aggregator array), and then the row must list every finding it covers by name. Collapsed rows are offered as one decision in step 4.

After the tables and before step 4, print a legend for the export buckets that appear in the report (omit buckets with no findings, and omit the legend if no export, type or test-only-export findings exist). Use this wording, one line per bucket, with the default fix:

```
Legend
  in use         A production file needs the exported name (imports it, public API, or dynamic load). Fallow's finding is a false positive. Fix: none.
  internal only  Used only inside its own file. `export` serves no production use. Fix: remove `export`.
  test-only      Not used in its own file. Only tests use it. Production-dead code its tests keep alive. Fix: delete the symbol and the tests that cover only it.
  dead           Not used anywhere, including tests. Fix: delete the symbol.
```

End the report body with a Verification block, filled in from what you actually ran:

```
Verification
  Findings checked:            <n>
  fallow --trace run on:       <n> findings (<m> more covered by <k> shared chains, one traced per chain)
  sem callers run on:          <n> findings (or "sem not installed")
  Subagents used:              <n> (or "none, <n> findings was below the threshold")
```

Compare it against the requirements in step 2 before you print. If anything is short, go back and do it first. Do not print a Verification block that admits a skipped required step, and do not describe verification you did not do.

Number findings continuously across the report so the user can refer to them (for example "fix 3, ignore 7"). End with a short summary and note any command that failed.

## 4. Offer actions

Recommend fixing real findings. Do not recommend suppressing or ignoring a finding because the fix is large, tedious or touches many tests. Effort is not a reason to ignore. Ignore is for findings that are not real: in-use false positives, and exports that are deliberately public. Offer ignore for a real finding only as the alternative, listed second, when the user asks for it, and state it neutrally.

For each finding that is true, internal only, test-only or dead, offer fix or ignore, per finding or per collapsed row, not as one batch. Let the user answer with a list of numbers. The fix for each bucket includes everything needed to keep the repo passing:

- **Internal only:** remove `export`. If tests import the symbol, the fix also updates those tests to go through the public path (for example, constants listed in a same-file array should be reached through that array or its public registry). Count the affected test files and say how many. Offer to do it in batches, for example by directory, and offer to start with the smallest batch.
- **Test-only:** delete the symbol and the tests that cover only it.
- **Dead:** delete the symbol.

Also offer a suggested config or ignore change for false positives and in-use findings, but do not apply it without being asked.

Do not change anything before the user answers. Then:

- Fix: make the change in small, reviewable steps and run the tests after each batch. Remove a dependency with the package manager's remove command, break a cycle by moving the shared piece, delete files or symbols as above. Ask first for any of these, because project agent instructions (AGENTS.md, CLAUDE.md, CONTRIBUTING) often require approval for these: deleting tracked files, removing a public export, type or function, and changing dependencies.
- Ignore: add the narrowest fallow suppression (an inline comment or a `.fallowrc.json` entry). Confirm the form with `<fallow> explain <issue-type>` if unsure. Add a short reason.

After changes, re-run the affected fallow command and the project's own checks: the lint, type-check, test and build scripts in `package.json`, run through the project's package manager, plus any checks that the project's agent instructions require before work is complete. Report the commands and results.
