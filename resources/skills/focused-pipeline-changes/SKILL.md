---
name: focused-pipeline-changes
description: Keeps edits to nf-core pipelines small, justified and verified. Use when fixing a bug, adding a tool option, wiring a module or refactoring in an nf-core pipeline, when a run succeeds but outputs are missing, or when reviewing a diff for unrelated changes.
license: MIT
---

# Make focused pipeline changes

Apply this skill alongside the pipeline's `AGENTS.md`, which takes precedence. Skip it for typo fixes and version bumps made by nf-core tools.

## Resolve assumptions before editing

Read these facts from the checkout:

- Publishing style: `publishDir` in `conf/modules.config`, or an `output` block in `main.nf`.
- Meta map keys: `subworkflows/local/utils_nfcore_{name}_pipeline/main.nf` creates them.
- Installed components: `modules.json` lists every nf-core module and subworkflow.
- Oldest supported Nextflow version: `manifest.nextflowVersion` in `nextflow.config`.

Ask the user about scientific choices. The [nf-core AI policy](https://nf-co.re/ai_policy) reserves tools, default parameters and statistical methods for people. A request such as "filter low-quality reads" leaves the tool and the threshold open, so propose options and wait for an answer.

If a request has two plausible readings, present both with the files each one would touch. State any remaining assumption in your reply before the first edit.

## Choose the smallest change

Use the first row that meets the need:

| Need                                        | Change                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| Pass an option to a tool                    | `ext.args` in `conf/modules.config`                                       |
| Rename an output file                       | `ext.prefix` in `conf/modules.config`                                     |
| Run without an optional input file          | Pass `[]` for that input                                                  |
| Run one module twice with different options | `include { TOOL as TOOL_STRICT }` and a `withName` selector for the alias |
| Add a tool                                  | `nf-core modules install {tool}`                                          |
| Add a tool that nf-core/modules lacks       | Local module created with nf-core tools                                   |

Add a pipeline parameter only if users need to set the value at launch. Each parameter needs a default in `params` of `nextflow.config` and an entry in `nextflow_schema.json` (the schema default does not backfill at runtime), and becomes part of the public interface.

Leave out code that serves no current request:

- Checks that `nextflow_schema.json` or `assets/schema_input.json` already perform.
- A subworkflow that wraps a single process call.
- Parameters and `if` branches for cases the user did not mention.

## Define the check before editing

Choose evidence that fails now and passes after the change:

| Change             | Evidence                                                                         |
| ------------------ | -------------------------------------------------------------------------------- |
| Bug fix            | An nf-test case that fails on the base revision and passes on the branch         |
| New tool option    | The option appears in `.command.sh` in the task work directory                   |
| New module         | The process has one finished task per expected sample in the trace file          |
| Channel change     | The number and content of emitted items match the samplesheet                    |
| Refactor           | Existing snapshots pass unchanged                                                |
| New published file | The file exists under `--outdir` and in the snapshot, or matches an ignore entry |

Run the check on the base revision first. A failure that already exists there belongs in the report, outside the diff.

Exit status 0 is insufficient evidence. Nextflow reports success when a channel is empty and a process never runs. Read [silent-failures.md](references/silent-failures.md) before changing channel operators, `ext` settings or snapshots, and when outputs are missing from a successful run.

## Keep the diff to the request

Compare the working tree with the target branch before each commit. Use the remote that points at the nf-core repository, by convention `upstream`. `origin` is usually a fork, and its `dev` can be outdated:

```bash
git fetch upstream dev
git diff --merge-base upstream/dev --stat
git diff --merge-base upstream/dev --name-only -- modules/nf-core subworkflows/nf-core
```

The last command lists changes to shared components. Every path it prints needs an install, an update or a patch recorded in `modules.json`.

- Trace each changed hunk to the request. Revert hunks that have no link to it.
- Add the `CHANGELOG.md` line that `AGENTS.md` asks for, as part of the request. If the PR number is unknown, write the line without the number and tell the user.
- Stage your edit, then run `nextflow lint -format` on the file. Add `-harshil-alignment` if the file aligns its `include` braces. The formatter rewrites the whole file, and `git diff` then shows only its hunks. Keep those in lines you touched and revert the rest.
- Tell the user if the base revision of a file needs formatting, and leave its other lines as they are.
- Match the surrounding style, including channel names and alignment.
- Remove what your change orphans: `include` statements, `withName` selectors, parameters and their schema entries.
- Report unrelated defects to the user and leave the code as it is.

## Report the result

List the assumptions you made, the checks you ran with their outcomes, the checks you could not run, and the unrelated problems you found. Give the exact command for each check so that a reviewer can repeat it.

## Attribution

The structure follows the four principles in [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/tree/2c606141936f1eeef17fa3043a72095b4765b9c2), which derive from Andrej Karpathy's observations on coding agents. That repository declares MIT in its README and has no licence file or copyright notice to reproduce. The nf-core guidance and examples are original, under the [MIT licence](LICENSE).
