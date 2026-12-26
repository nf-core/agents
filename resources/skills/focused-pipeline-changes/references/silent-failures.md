# Silent failures

Each case completes with exit status 0 or a passing test while the result is wrong. The examples were run with Nextflow 25.10.4 and 26.10.9, and nf-test 0.9.5.

## A changed meta map empties a join

`join` matches on the whole meta map. Adding a key on one side leaves no matching items, and downstream processes never start.

```nextflow
workflow {
    ch_reads = channel.of([[id: 'a'], 'a.bam'], [[id: 'b'], 'b.bam'])
    ch_index = ch_reads.map { meta, bam -> [meta + [sorted: true], bam + '.bai'] }

    ch_reads.join(ch_index).view()
}
```

This workflow prints nothing. Join on a stable key and restore the meta map afterwards:

```nextflow
workflow {
    ch_reads = channel.of([[id: 'a'], 'a.bam'], [[id: 'b'], 'b.bam'])
    ch_index = ch_reads.map { meta, bam -> [meta + [sorted: true], bam + '.bai'] }

    ch_reads
        .map { meta, bam -> [meta.id, meta, bam] }
        .join(ch_index.map { meta, bai -> [meta.id, bai] }, failOnMismatch: true, failOnDuplicate: true)
        .map { _id, meta, bam, bai -> [meta, bam, bai] }
        .view()
}
```

`meta.id` must be unique per item. Include further keys, such as a lane or replicate, when one sample has several items.

## A partial join drops samples

`join` discards unmatched items by default. Set `failOnMismatch: true` when every sample must have a partner:

```nextflow
workflow {
    ch_reads = channel.of([[id: 'a'], 'a.bam'], [[id: 'b'], 'b.bam'])
    ch_index = channel.of([[id: 'a'], 'a.bam.bai'])

    ch_reads.join(ch_index, failOnMismatch: true).view()
}
```

The run stops with `Join mismatch for the following entries: key=[id:b]`. Use `remainder: true` if missing partners are valid, and handle the resulting `null` values.

## An assignment to meta leaks into other branches

Channels pass the same map object to every consumer. `meta.trimmed = true` inside `map` therefore changes the meta map in unrelated branches, depending on execution order. Create a new map:

```nextflow
workflow {
    ch_reads = channel.of([[id: 'a'], 'a.fastq.gz'])

    ch_reads.map { meta, reads -> [meta + [trimmed: true], reads] }.view()
    ch_reads.view()
}
```

Use `meta.subMap('id', 'single_end')` to drop keys. Search for existing assignments with `rg -n 'meta\.\w+\s*=[^=~]' workflows subworkflows/local`.

## An empty channel skips a process

A process with an empty input channel never runs, and the pipeline still succeeds. Guard channels that must contain data:

```nextflow
workflow {
    ch_reads = channel.of([[id: 'a', single_end: false], 'a.fastq.gz'])

    ch_reads
        .filter { meta, _reads -> meta.single_end }
        .ifEmpty { error("No single-end samples found") }
        .view()
}
```

Count finished tasks per process when you verify a run, and compare the list with the processes the change should run: a process that never ran does not appear. The template writes the trace file to `pipeline_info` in the output directory:

```bash
awk -F'\t' 'NR == 1 { for (i = 1; i <= NF; i++) c[$i] = i; next }
    $c["status"] ~ /^(COMPLETED|CACHED)$/ { sub(/ \(.*/, "", $c["name"]); n[$c["name"]]++ }
    END { for (p in n) print n[p], p }' results/pipeline_info/execution_trace_*.txt
```

## A second ext.args replaces the first

Configuration files merge by key. The last `ext.args` for a process replaces earlier strings, and other keys such as `ext.prefix` survive. Load order decides which file wins:

- The template includes `conf/modules.config` after the profiles, so it overrides `ext.args` set in `conf/test.config`.
- A file passed with `-c` overrides `conf/modules.config` and removes the options set there.

Print the resolved value with every profile and config file that the run uses. The `-c` option goes before `config`:

```bash
nextflow -c custom.config config -profile test -o flat | grep 'ext.args'
```

Change the option in `conf/modules.config`, or repeat the full argument string in the file that wins.

## A selector matches no process

A misspelt `withName` selector produces the warning `There's no process matching config selector` and has no other effect. The process runs with default arguments. Search the log after each selector change:

```bash
grep 'no process matching config selector' .nextflow.log
```

The warning is expected for selectors of processes that the chosen parameters disable. Confirm the option in `.command.sh` for any process you configured.

## A new snapshot test passes on its first run

nf-test records a missing snapshot and reports a pass, so the first run accepts any output. Inspect the new `.snap` file for empty channels, unexpected file names and the checksum of an empty file, `d41d8cd98f00b204e9800998ecf8427e`.

Run the test again with `--ci`, which fails if a snapshot is missing:

```bash
nf-test test tests/default.nf.test --profile +docker --ci
```

`--update-snapshot` records whatever the current code produces. Run the test without it first, read the reported difference, and explain each changed entry in the PR.
