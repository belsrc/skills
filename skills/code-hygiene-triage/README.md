# code-hygiene-triage

Find unused code, unused dependencies and import cycles. Verify each finding. Then fix it or ignore it.

## Table of contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [What is code-hygiene-triage?](#what-is-code-hygiene-triage)
- [Why code-hygiene-triage?](#why-code-hygiene-triage)
- [How it works](#how-it-works)
- [Example](#example)
- [Further reading](#further-reading)
- [License](#license)

## Installation

Install the skill with the `skills` CLI:

```bash
npx skills add https://github.com/belsrc/skills --skill code-hygiene-triage
```

To install it by hand, copy the skill folder into a skills directory that your agent reads. In a repository, use `.agents/skills/`.

```bash
cp -r code-hygiene-triage /path/to/your-repo/.agents/skills/
```

The skill needs these tools:

- Node.js and one package manager: pnpm, npm, yarn or bun.
- fallow, installed in the project.
- sem (optional). The skill uses it when `sem` is on your `PATH`. It needs Rust and cargo to install.

Install fallow as a dev dependency. The command depends on your package manager:

```bash
pnpm add -D fallow
npm install --save-dev fallow
yarn add --dev fallow
bun add --dev fallow
```

To install sem, use cargo:

```bash
cargo install --locked sem-cli
```

The skill reads the `packageManager` field in `package.json`, then the lockfile, to pick the right command runner. It starts subagents when a report has many findings, so use an agent harness that supports them.

## Quick start

Start your agent at the repository root. Run the skill by name. In pi, the command is:

```text
/skill:code-hygiene-triage
```

The skill sets `disable-model-invocation: true`, so the agent never starts it on its own. Other harnesses use other commands, and some ignore this key. Read your harness documentation.

The agent runs six fallow checks and verifies every finding. Then it prints a report and asks which findings to fix or ignore. It changes no file before you answer.

## What is code-hygiene-triage?

code-hygiene-triage is an agent skill. A skill is a `SKILL.md` file with instructions that an AI coding agent follows. This skill covers these checks:

- Unused dependencies
- Unused type exports
- Unused files
- Unused exports
- Exports that only tests use
- Import cycles

The skill reports. It does not change code on its own. You choose each fix.

## Why code-hygiene-triage?

fallow is a static analyzer, and static analysis has blind spots. A symbol that looks unused can be loaded through a registry, a dynamic `import()` or a plugin. If you delete every raw finding, you can break the project.

This skill treats each finding as a claim to disprove. It traces the finding with `fallow --trace`, `sem callers` and `grep` before it reports a verdict. For large reports, it starts subagents in parallel. The report ends with a Verification block that lists what the agent ran.

The skill also sorts export findings into four buckets. Each bucket has one default fix, so you do not have to decide what "unused" means for each symbol.

If you only need the raw fallow output, run fallow directly.

## How it works

### Checks

The skill runs these commands. `<fallow>` stands for the runner that matches your package manager, for example `pnpm exec fallow`.

| Command | Finds |
|---|---|
| `<fallow> dead-code --unused-deps` | Unused dependencies |
| `<fallow> dead-code --unused-types` | Unused type exports |
| `<fallow> dead-code --unused-files` | Unused files |
| `<fallow> dead-code --unused-exports` | Unused exports |
| `<fallow> dead-code --test-only-exports` | Exports that only tests import |
| `<fallow> architecture --cycles` | Import cycles |

Fallow exits with a non-zero code when it finds issues. The skill does not treat this as a failure.

### Verdicts

Every export, type and test-only export gets one of four verdicts:

| Verdict | Meaning | Default fix |
|---|---|---|
| in use | A production file imports the name, it is public API, or code loads it dynamically. The fallow finding is a false positive. | None |
| internal only | Only its own file uses it. The `export` keyword serves no production use. | Remove `export`, and update the tests that import it |
| test-only | Its own file does not use it. Only tests use it. | Delete the symbol and the tests that cover only it |
| dead | Nothing uses it, not even tests. | Delete the symbol |

A symbol that is listed in a same-file array and reached only through that array is internal only. The array is the consumer.

Dependency, file and cycle findings get one of three verdicts: true, false positive or uncertain. The skill uses "uncertain" only after it traced the finding and a person must decide.

### Verification

The skill requires these steps. The agent cannot replace them with a cheaper check.

1. Run `fallow --trace` on every export finding.
2. Run `sem callers` on every export finding, if `sem` is installed.
3. Trace one member of each shared array chain, and follow it to the production `import()` or entry point.
4. Start subagents when the report has more than 10 findings, or more than 5 in one category.

`sem` misses some references, such as cross-file array spreads and dynamic loads. The skill treats "no callers" as a lead, not as proof.

### Report

The report has these parts:

- One table for each category, with a count line, a verdict for each finding and one line of evidence.
- A legend for the verdict names.
- A Verification block with the number of findings traced, the tools used and the number of subagents.

### Fixes

After you answer, the skill makes changes in small steps and runs the tests after each batch. It recommends a real fix for every real finding. It offers "ignore" only for false positives and for exports that are public on purpose, or when you ask for it. It asks for approval before it deletes tracked files, removes public exports or changes dependencies.

When the changes are done, the skill runs the affected fallow command again. Then it runs the lint, type-check, test and build scripts from `package.json`, and any checks that your agent instructions require.

## Example

This is a shortened sample report. The findings come from a real repository. The numbers in the Verification block are examples.

```text
Unused exports (8 raw / 0 in use / 7 internal only / 0 test-only / 1 dead / 0 uncertain)

| # | Location                               | Export             | Verdict       | Evidence                           |
|---|----------------------------------------|--------------------|---------------|------------------------------------|
| 1 | go/documentation/comment-helpers.ts:43 | isDirectiveComment | internal only | Used at :56 in the same file.      |
| 8 | utils/bundle-classification.ts:114     | filterSharedAssets | dead          | Only a JSDoc example refers to it. |

Legend
  internal only  Used only inside its own file. Fix: remove `export`.
  dead           Not used anywhere, including tests. Fix: delete the symbol.

Verification
  Findings checked:        88
  fallow --trace run on:   22 findings (66 more covered by 16 shared chains, one traced per chain)
  sem callers run on:      22 findings (66 more covered by 16 shared chains)
  Subagents used:          7
```

## Further reading

- [SKILL.md](./SKILL.md) has the full instructions that the agent follows.
